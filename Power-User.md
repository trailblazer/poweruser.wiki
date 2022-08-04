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
# 02-August-2022
gem "trailblazer-rails", github: "trailblazer/trailblazer-rails", branch: "dsl-1.0" # if you use Rails anywhere
gem "trailblazer", ">= 2.1.1.beta1"
```

# Want to help?

* Visualizer for taskWrap/input/output (TBD)