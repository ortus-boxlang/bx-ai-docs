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
| `typesafe` | `jev-latest` | `TYPESAFE_API_KEY` | No |
| `novita` | `jev-1.14` | `NOVITA_API_KEY` | With `autotrust/jev-27b-vl` |
| `openrouter` | `~typesafe/jev-latest` | `OPENROUTER_API_KEY` | No |
| `perplexity` | `pplx-decider-latest` | `PERPLEXITY_API_KEY` | No |
| `cloudflare` | `clef` | `CLOUDFLARE_API_KEY`, `CLOUDFLARE_ACCOUNT_ID` | No |
| `openai` | `gpt-6-luna` | `OPENAI_API_KEY` | Yes |
| `mock` | | None | No |

Add an image with `image()`, as a URL or a data URI:

```javascript
aiDecide().provider( "openai" ).image( screenshotUrl ).yesNo( "hasError", "Does this show an error?" ).run( "A support screenshot" )
```

## ⚙️ Settings

```json
"decisions": {
    "defaultProvider": "typesafe",
    "defaultModel": "",
    "defaultApiKey": ""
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
