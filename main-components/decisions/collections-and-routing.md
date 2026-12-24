---
description: Filter, rank, pick and route content with a decision model
icon: route
---

# Collections and Routing

{% hint style="info" %}
Since BoxLang AI **3.9.0**.
{% endhint %}

These helpers live on any decision. Build one with a provider and reuse it:

```javascript
check = aiDecide().provider( "typesafe" )
```

## Filter

Keep the items for which the answer is yes. The third argument is the threshold, `0.5` by default.

```javascript
leads    = check.filter( messages, "Is this a real sales lead?", 0.7 )
relevant = check.filter( documents, "Is this about billing?" )   // documents are judged by content
```

## Rank

Sort from the highest score to the lowest. Pass your own levels, lowest first, as the third argument.

```javascript
ordered = check.rank( tickets, "How urgent is this?" )
```

`filter()`, `rank()` and `selectTools()` make one decision per item: the first on its own, the rest in parallel, at most 10 at a time. Change it with `concurrency()`, see [Rate Limits](README.md#rate-limits).

## Pick

Choose one of up to 255 candidates: strings, agents, tools or structs with a `name` and optional `description`.

```javascript
agent = check.pick( agents, "Who should handle this?", message )
```

## Select Tools

Give a model only the tools a request needs:

```javascript
agent = aiAgent( tools: check.selectTools( message, allTools ) )
```

## Branch

Route an input to an agent, model, pipeline or closure:

```javascript
router = check.branch( "How complex is this?", {
        simple  : { description: "A short factual question", run: aiModel( "groq" ) },
        complex : { description: "Needs reasoning", run: aiModel( "claude" ) }
    } )
    .minConfidence( 0.6 )
    .otherwise( aiModel() )

answer = router.run( message )
```

Without `otherwise()`, an unconfident or refused answer throws `DecisionUnanswered`.
