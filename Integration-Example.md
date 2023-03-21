The `README` defines a simple integration that could be done with `step_wise` telemetry events, but the following is a more thorough general solution to (JSON) logging of `step_wise` results and errors:

To setup the integration, you could create a module (`MyApp.StepwiseIntegration` in this case) with a function to attach to telemetry events and call in in your `application.ex`:

```elixir
defmodule MyApp.Application do
  def start(_type, _args) do
    # ...

    MyApp.StepwiseIntegration.install()

    # ...
  end

  # ...
end
```

This is an implementation of that module which logs results and errors.  To avoid large logs, records given to and returned from steps are trimmed to just fields which are most useful for debugging (`id`, `name`, and fields that end in `_id`, defined in the `strip_to_debugging_fields` function).  For any structs a `type` key is outputted to identify it and a function is defined (`customize_fields`) which can be used for customization of behavior for different records.  All values added to the logs are done under the `step` key to isolate them.

```elixir
defmodule MyApp.StepwiseIntegration do
  require Logger

  @max_logged_entries 10

  def install do
    if Application.get_env(:my_app, :env) != :test do
      :telemetry.attach_many(
        __MODULE__,
        [
          # [:step_wise, :step, :start]
          [:step_wise, :step, :stop]
        ],
        &__MODULE__.handle/4,
        []
      )
    end
  end

  def handle(
        [:step_wise, :step, :stop],
        %{duration: duration},
        %{module: module, func_name: func_name, result: {:error, exception}} = metadata,
        _config
      ) do
    maybe_capture_exception(exception)

    error_type =
      case exception do
        %StepWise.StepFunctionError{raised?: raised?} ->
          if(raised?, do: "raised", else: "returned")

        %StepWise.Error{} ->
          "step_wise_error"

        _ ->
          # This shouldn't happen
          "--UNKNOWN--"
      end

    Logger.warn("Error in #{module}.#{func_name}: #{Exception.message(exception)}",
      step: %{
        module: Macro.to_string(module),
        func_name: func_name,
        input: strip_to_debugging_fields(metadata.input),
        context: strip_to_debugging_fields(metadata.context),
        error: %{
          type: error_type,
          exception: strip_to_debugging_fields(exception)
        },
        duration: duration
      }
    )
  end

  def handle(
        [:step_wise, :step, :stop],
        %{duration: duration},
        %{module: module, func_name: :steps, result: {:ok, value}} = metadata,
        _config
      ) do
    Logger.info("Successful result in #{module}.steps",
      step: %{
        module: Macro.to_string(module),
        func_name: :steps,
        input: strip_to_debugging_fields(metadata.input),
        context: strip_to_debugging_fields(metadata.context),
        output: strip_to_debugging_fields(value),
        duration: duration
      }
    )
  end

  def handle(_event, _measurements, _metadata, _config), do: nil

  defp maybe_capture_exception(%StepWise.StepFunctionError{
         raised?: true,
         value: exception,
         stacktrace: stacktrace,
         func: func
       }) do
    function_info = Function.info(func)

    Sentry.capture_exception(
      exception,
      stacktrace: stacktrace,
      extra: %{module: function_info[:module], func_name: function_info[:name]}
    )
  end

  defp maybe_capture_exception(_), do: nil

  # This function exists to reduce the data that is sent to logs down to
  # the fields that are the most useful for debugging.  Currently that is
  # just identifying fields (`id` or `*_id` fields, along with `type` fields
  # to identify structs), but it could be other things later if we can
  # algorithmically identify fields which would be generically helpful when
  # debugging
  #
  # Maybe this belongs in a different function if it's more generally useful?
  # Feel free to do that if so!
  def strip_to_debugging_fields(data, sub_value? \\ false)

  def strip_to_debugging_fields(%Ecto.Changeset{changes: changes, params: params}, _sub_value?) do
    %{
      changes: changes,
      params: params
    }
    |> strip_to_debugging_fields(true)
    |> Map.put(:type, Macro.to_string(Ecto.Changeset))
  end

  def strip_to_debugging_fields(
        %StepWise.StepFunctionError{
          raised?: raised?,
          value: value,
          stacktrace: stacktrace,
          func: func
        },
        _sub_value?
      ) do
    %{
      type: "StepWise.StepFunctionError",
      raised: raised?,
      value: strip_to_debugging_fields(value),
      stacktrace: format_stacktrace(stacktrace),
      func: func
    }
  end

  def strip_to_debugging_fields(exception, _sub_value?) when is_exception(exception) do
    exception
    |> Map.from_struct()
    |> Map.delete(:__exception__)
    |> Map.put(:message, Exception.message(exception))
    |> Map.put(:type, Macro.to_string(exception.__struct__))
  end

  def strip_to_debugging_fields(%module{} = struct, _sub_value?) do
    map =
      struct
      |> Map.from_struct()
      |> strip_to_debugging_fields(true)

    if map_size(map) > 0 do
      map
      |> Map.put(:type, Macro.to_string(module))
      |> customize_fields(module, struct)
    else
      map
    end
  end

  def strip_to_debugging_fields(map, sub_value?) when is_map(map) do
    map
    |> Enum.map(fn
      {key, value} when is_map(value) or is_list(value) ->
        {key, strip_to_debugging_fields(value, true)}

      {key, value} ->
        {key, value}
    end)
    |> Enum.filter(fn
      {_, :__LIST_WITHOUT_ITEMS__} ->
        false

      {_, nil} ->
        !sub_value?

      {key, _} when key in [:id, "id", :name, "name"] ->
        true

      {key, value} ->
        Regex.match?(~r/[a-z](_id|Id|ID)$/, to_string(key)) or
          (is_map(value) and map_size(value) > 0) or
          is_list(value)
    end)
    |> Enum.into(%{})
  end

  def strip_to_debugging_fields(list, sub_value?) when is_list(list) do
    if length(list) > 0 and Keyword.keyword?(list) do
      list
      |> Enum.into(%{})
      |> strip_to_debugging_fields(true)
    else
      result = Enum.map(list, &strip_to_debugging_fields(&1, true))

      cond do
        Enum.empty?(result) ->
          []

        Enum.any?(result, &stripped_value_is_valuable?(&1, sub_value?)) ->
          truncate_list_to(result, @max_logged_entries)

        true ->
          :__LIST_WITHOUT_ITEMS__
      end
    end
  end

  def strip_to_debugging_fields(value, _sub_value?), do: value

  defp truncate_list_to(list, size)
       when is_list(list) and is_integer(size) and length(list) <= size,
       do: list

  defp truncate_list_to(list, size) when is_list(list) and is_integer(size) do
    Enum.take(list, size) ++ ["... #{length(list) - size} additional item(s) truncated ..."]
  end

  defp customize_fields(map, MyApp.Accounts.User, original) do
    map
    |> Map.put(:name, original.name)
    |> Map.put(:is_admin, original.is_admin)
  end

  defp customize_fields(map, _, _), do: map

  # Turns stacktrace into an array of strings for readability in logs
  def format_stacktrace(stacktrace) do
    stacktrace
    |> Exception.format_stacktrace()
    |> String.split("\n", trim: true)
    |> Enum.map(&String.trim/1)
  end

  defp stripped_value_is_valuable?(map, _) when is_map(map), do: map_size(map) > 0
  defp stripped_value_is_valuable?(list, _) when is_list(list), do: length(list) > 0
  defp stripped_value_is_valuable?(_, true), do: false
  defp stripped_value_is_valuable?(_, _), do: true
end
```