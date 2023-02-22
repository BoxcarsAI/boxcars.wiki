---
title: "Boxcar Google Search"
description: "A BoxCar that use the SERP api to retrieve information from a Google Search"
---


## What is it?
This boxcar enables the engine to get results from a Google Search. Under the covers, this BoxCar uses the [SERP Api](https://serpapi.com/). To use this BoxCar, you'll need to set the `SERPAPI_API_KEY` to your SERP API Key. Their free tier supports up to 100 queries a month. 

## Why do you use it?
If you want to get results from a Google Search in your app, then you can use this BoxCar. Let's say you want to retrieve the weather in Austin, TX this BoxCar will let you make the call and get the results.

## How do you use it?



```ruby
search = Boxcars::Serp.new
puts search.run "What is the high temperature in Austin, TX today?"

```
