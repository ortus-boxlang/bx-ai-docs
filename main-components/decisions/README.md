---
description: Typed yes/no, choice and score questions answered with probabilities by decision models
icon: scale-balanced
---

# Decisions

{% hint style="info" %}
Since BoxLang AI **3.9.0**.
{% endhint %}

A decision model answers typed questions about a piece of content with **probabilities** instead of prose. Use it to classify, gate, route and rank, where a chat model would be slower, cost more and hand you free text to parse.

| Question | Call | You read |
| --- | --- | --- |
| Yes or no | `yesNo()` | `isYes()`, `getProbability()` |
| Pick one option | `choice()` | `getChoice()`, `getConfidence()` |
| Grade on levels | `score()` | `getScore()` (0 is the lowest level) |

## 🚀 Ask

```javascript
result = aiDecide(
    state    : message,
    questions: { isSpam: { type: "boolean", instructions: "Is this spam?" } },
    options  : { provider: "typesafe" }
)

if ( result.isYes( "isSpam", 0.9 ) ) {
    discard( message )
}
```

`state` is the content to judge: text, data or a document.

## ♻️ Build Once, Run Many Times

A decision built without a `state` is a reusable runnable:

```javascript
triage = aiDecide()
    .provider( "typesafe" )
    .yesNo( "isSpam", "Is this spam?" )
    .choice( "intent", "What do they want?", { sales: "Pricing or a quote", support: "Help", other: "Anything else" } )
    .score( "urgency", "How urgent is it?", [ "low", "medium", "high" ] )

result = triage.run( message )

result.getProbability( "isSpam" )
result.getChoice( "intent" )
result.getScore( "urgency" )
result.getConfidence( "intent" )

// async, and as a step of a pipeline
future = triage.runAsync( message )
router = triage.transform( answers => answers.getChoice( "intent" ) )
```

### Acting on Thresholds

Branches are checked in the order written and only the first match runs, so write them from high to low:

```javascript
result.match( "isSpam" )
    .above( 0.9, () => drop() )
    .above( 0.5, () => review() )
    .otherwise( () => send() )
```

## 🧩 Decision Sets

Keep the questions in a class:

```javascript
class extends="bxModules.bxai.models.decisions.AiDecisionSet" {

    function configure(){
        yesNo( "isSpam", "Is this spam?" )
        choice( "intent", "What do they want?", [ "sales", "support", "other" ] )
    }

}
```

```javascript
result = aiDecide( new ContactTriage() ).run( message )
```

## 🔌 Providers

| Provider | Default model | Environment variables | Images |
| --- | --- | --- | --- |
| `typesafe` | `jev-latest` | `TYPESAFE_API_KEY` | Yes (beta) |
| `novita` | `jev-1.14` | `NOVITA_API_KEY` | With `autotrust/jev-27b-vl` |
| `openrouter` | `~typesafe/jev-latest` | `OPENROUTER_API_KEY` | Yes |
| `perplexity` | `pplx-decider-latest` | `PERPLEXITY_API_KEY` | Yes |
| `cloudflare` | `clef` | `CLOUDFLARE_API_KEY`, `CLOUDFLARE_ACCOUNT_ID` | Yes |
| `openai` | `gpt-6-luna` | `OPENAI_API_KEY` | Yes |
| `mock` | | None | No |

Add an image with `image()`. A data URI works with every provider that supports images. A URL only works where the provider fetches it (OpenAI and some OpenRouter models). Perplexity, Cloudflare and TypeSafe throw a clear error for a URL: the module never downloads it for you. Size and count limits differ per provider.

`image()` returns a copy of the decision, so a reused decision sends only the images of that run. A [decision set](#decision-sets) that always judges a fixed image calls `addImage()` in `configure()`.

{% hint style="warning" %}
**TypeSafe images are in beta.** They are sent behind TypeSafe's `TypeSafe-Danger-Zone-Images` header, PNG and JPEG only, and may change.
{% endhint %}

```javascript
aiDecide().provider( "openai" ).image( screenshotUrl ).yesNo( "hasError", "Does this show an error?" ).run( "A support screenshot" )
```

## ⚙️ Settings

```json
"decisions": {
    "defaultProvider": "typesafe",
    "defaultModel": "",
    "defaultApiKey": "",
    "concurrency": 10
}
```

The call wins, then `options.profile` (a [profile](../profiles.md) gives its provider, key and options, not its chat params), then these settings, then the module's `provider`.

## 🛟 Resilience

```javascript
triage
    .fallback( [ "novita", "openrouter" ] )  // tried in order when a provider fails
    .timeout( 5 )                            // seconds
    .cacheFor( 10 )                          // minutes

// ask several and average their probabilities
aiDecide().consensus( [ "typesafe", "openai" ] ).yesNo( "isSpam", "Is this spam?" ).run( message )
```

* Fallback and consensus providers use their own model and `<PROVIDER>_API_KEY`. The first provider's key, endpoint and headers are never sent to them.
* OpenAI decisions use `options.decisionURL`, not `baseURL`: set it when you go through a proxy.
* A question that a provider refuses counts as not answered: reading it throws `DecisionUnanswered`.

## 🚦 Rate Limits

`filter()`, `rank()` and `selectTools()` judge each item with its own request. At most **10** items are in flight at once.

```javascript
aiDecide().concurrency( 5 ).retries( 2 ).filter( messages, "Is this spam?" )
```

Both can also be set for one provider. For concurrency the call wins over the provider settings, which win over the `decisions` settings. Retries follow the [module order](../../getting-started/configuration.md#retries), with `providers.<name>.decisions.retries` and `decisions.retries` checked for decisions only.

```json
"providers": {
    "perplexity": { "decisions": { "concurrency": 5, "retries": 3 } }
}
```

* The limit applies to each call: two calls running together can have twice as many requests in flight.
* With `consensus()` each item is one request per provider.
* **Retries need BoxLang 1.20 or later.** A 429 or 503 is sent again up to 3 times, waiting as the `Retry-After` header says, else 1, 2 and 4 seconds, never more than 30. If the provider asks for longer, the request fails at once. Older versions send each request once.
* Retries apply to `run()` and the agent guard too. A rate limited request is then slow rather than failing fast: `retries( 0 )` turns them off.

## 📏 Evals

Measure a decision before you trust it:

```javascript
report = triage.evals( [
    { input: "Buy followers now", expected: { isSpam: true } },
    { input: "Can I get a quote?", expected: { isSpam: false, intent: "sales" } }
] ).threshold( 0.7 ).report()

report.accuracy
report.questions.isSpam.falsePositives
report.failures
```

## 🧪 Testing Without a Provider

```javascript
aiDecide().provider( "mock", { providerOptions: { mockAnswers: { isSpam: 0.97 } } } )
```

An answer can also be a closure that receives the content: `{ isSpam: text => text contains "winner" ? 0.9 : 0.1 }`.

## 📚 Next

* [Collections and Routing](collections-and-routing.md)
* [DecisionGuardMiddleware](../middleware/decision-guard.md)
* [aiDecide() reference](../../advanced/reference/built-in-functions/aidecide.md)
* [Runnable examples](https://github.com/ortus-boxlang/bx-ai/tree/development/examples/decisions)
