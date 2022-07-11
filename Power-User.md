We will have a full-blown community site online "soon", where we announce changes, reach out for testing campaigns, reward you, and much more.  Until this is done, we are using this wiki to announce testing campaigns.

# New features / please test!

## 🏄 DSL 1.0

(11-July-2022)

In `trailblazer-activity-dsl-linear` release 1.0 we 
* introduce composable input/output filters using `In()`, `Out()` and `Inject()`
* have a consistent interface for altering pipelines, the so called ADDS interface. This is great for sequence, and pipelines, and the taskWrap pipelines.
* Much better structuring of code, eg. a lot of "random" processing code is now cleanly structured as normalizer steps

### Gemfile

For testing, please change your `Gemfile`.

```ruby
# 11-July-2020 14:04
gem "trailblazer-activity-dsl-linear", github: "trailblazer/trailblazer-activity-dsl-linear"
gem "trailblazer-activity", github: "trailblazer/trailblazer-activity"
gem "trailblazer-developer", github: "trailblazer/trailblazer-developer"
gem "trailblazer-macro", github: "trailblazer/trailblazer-macro", branch: "dsl-1-0"
gem "trailblazer-operation", github: "trailblazer/trailblazer-operation", branch: "dsl-1-0"
gem "trailblazer-macro-contract", github: "trailblazer/trailblazer-macro-contract", branch: "dsl-10"
```

# Want to help?

* Visualizer for taskWrap/input/output (TBD)