---
description: Answer typed questions about content with probabilities from a decision model
icon: scale-balanced
---

# aiDecide

{% hint style="info" %}
Since BoxLang AI **3.9.0**.
{% endhint %}

Creates a decision: typed questions about some content, answered with probabilities. See [Decisions](../../../main-components/decisions/README.md).

## Syntax

```javascript
aiDecide( state, questions, params, options )
```

## Parameters

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `state` | any | No | | The content to judge, or an `AiDecisionSet` instance. Omit to only build |
| `questions` | struct | No | | `{ name: { type: "boolean"\|"choice"\|"score", instructions, criteria } }` |
| `params` | struct | No | `{}` | Request params, for example `{ model: "jev-latest" }` |
| `options` | struct | No | `{}` | `provider`, `apiKey`, `timeout`, `profile`, `providerOptions`... |

## Returns

* An `AiDecisionResponse` when `state` and `questions` are given.
* Otherwise an `AiDecision` to chain and `run()`.

## AiDecision Methods

| Method | Description |
| --- | --- |
| `provider( name, options )`, `model( name )`, `timeout( seconds )` | Configure the call |
| `fallback( providers )`, `consensus( providers )`, `cacheFor( minutes )` | Resilience |
| `ask( name, question )`, `yesNo()`, `choice()`, `score()` | Add questions |
| `image( source )` | Judge an image too: a data URI, or a URL where the provider fetches it |
| `concurrency( limit )` | Items `filter()`, `rank()` and `selectTools()` judge at once, default 10 |
| `retries( times )` | Retries of a 429 or 503, default 3, BoxLang 1.20+ |
| `run( input, params, options )`, `runAsync()` | Answer |
| `filter()`, `rank()`, `pick()`, `selectTools()`, `branch()` | [Collections and routing](../../../main-components/decisions/collections-and-routing.md) |
| `evals( samples )` | Measure against labelled samples |

## AiDecisionResponse Methods

| Method | Returns |
| --- | --- |
| `isAnswered( name )` | False when refused or absent |
| `getAnswer( name )` | The answer struct. Throws `DecisionUnanswered` |
| `isYes( name, threshold = 0.5 )` | Boolean |
| `getProbability( name, option )` | 0 to 1 |
| `getChoice( name )`, `getScore( name )`, `getConfidence( name )` | The answer |
| `match( name )` | A matcher: `above()`, `whenIs()`, `otherwise()` |
| `getMissing()` | Consensus providers that failed or refused a question |
| `getUsage()`, `getRaw()`, `toStruct()` | Token usage, provider response, plain data |

## Errors

| Type | When |
| --- | --- |
| `InvalidArgument` | A question is not valid |
| `UnsupportedCapability` | The provider does not support decisions |
| `AiDecisionError` | The provider request failed |
| `DecisionUnanswered` | Reading a question that was not answered |
