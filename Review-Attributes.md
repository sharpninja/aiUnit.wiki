# Review Attributes

aiUnit includes three stackable xUnit data attributes for AI review workflows:

- `[CodeReview]`
- `[PlanReview]`
- `[ProjectReview]`

Each attribute accepts one optional string prompt. If the prompt is null or
empty, aiUnit loads the canned YAML prompt for that review scope:

- `Review/Prompts/code-review.yaml`
- `Review/Prompts/plan-review.yaml`
- `Review/Prompts/project-review.yaml`

The decorated method receives the effective prompt as the first parameter and
the review result JSON as the second parameter.

```csharp
[Theory]
[CodeReview("Review this serializer for correctness.", Agent = "codex-subscription")]
public void ReviewSerializer(string prompt, string resultJson)
{
    AiUnitJsonAssertions.AssertValidJson(resultJson);
}
```

## Agent Selection

Use `Agent` for one named strategy or `Agents` for multiple named strategies.
Inline agent details can also be supplied:

- `Kind`
- `BaseUrl`
- `Model`
- `ApiKeyEnvVar`
- `Command`
- `TimeoutSeconds`
- `Temperature`
- `MaxTokens`

When multiple agents run for one review, aiUnit uses the default active strategy
to aggregate the individual reviews into one result JSON payload.

## Result Schema

The canned prompts include the aiUnit review-findings JSON schema, and aiUnit
also sends that schema as a structured tool definition when the configured
frontier client supports tools. Review methods should treat `resultJson` as
read-only evidence from the configured agent run.
