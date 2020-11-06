This page collects a couple of strategies you might use to set up Abort-Mission. Most probably there is no one-size-fits-all strategy we could offer, all of these have valid use cases when they can be considered advantageous. Please feel free to recommend additional strategy ideas by [sharing them in the issues section](https://github.com/nagyesta/abort-mission/issues/new/choose)!

## Fail-fast(er)

### Configuration

Use a single evaluator with a broad enough matcher to match all of your tests (using the any class matching regexp is ideal) with a low burn-in threshold and a low failure rate threshold.

### Use case

When you want to stop testing after the first few failures and your tests are very similar. For example if you are including all of your integration tests when they depend on the exact same thing, e.g. they load the same Spring context and initialize the same database or web service for your tests.

**Note:** Test frameworks or build tools tend to have an option to fail after the first failed test. If this is your goal, setting that parameter is a lot more simple.

### Pros

✔️ Can detect test initialization failures (which can be very time-consuming if the same failing context startup is repeated for a lot of tests)  
✔️ Easy to do  
✔️ Shows results early  
✔️ Configurable thresholds to stop test run after 5% or 10% failure rate only  

### Cons

❌ Prediction is flawed as it cannot find out why the tests are failing (each test is just one increment on a counter)  
❌ Missed opportunities

## 

### Configuration

### Use case
