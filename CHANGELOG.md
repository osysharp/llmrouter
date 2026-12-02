# Osysharp.LlmRouter — changes

## 1.0.0
On Osysharp.Llm 4.4.
- A model's input window is said once, where `Osysharp.Llm` keeps it — the model's `LlmPrice.InputWindow`, the price
  book (`SetModelPrice(…, inputWindow:)`), else its provider — and the router reads it from the facts of each call
  (`LlmTaskFacts.InputWindowOf(model)`). A prompt larger than a model's window drops that model, saying the window.
- ⚠ `RoutedModel.MaxInputTokens` is gone — a major change, so `use Osysharp.LlmRouter@1`: it declared the window a second time. Move the number to the model —
  `new LlmModel { …, Price = new LlmPrice { …, InputWindow = 8000 } }` — or leave it to the provider kit, which now
  says it for the models it knows.
- The rule id of an ordinary decision is `cost-tiered:3`.
