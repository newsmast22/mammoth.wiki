# Welcome to mammoth - Your Gateway to Newsmast's Mastodon Community!

## About Newsmast

The Newsmast Foundation is diverse, democratic and dedicated to building safe, committed knowledge-sharing networks that change social media for good. That’s why we stood up and took action by building Newsmast.

Newsmast is built on Mastodon’s open-source platform, bringing together key contributors, connections and conversations from around the Fediverse, an audience of around 2 million – from across the globe! There’s no algorithm, ads, or hidden agenda. Just good people trying to make a space where others can thrive.

## Communities

### If it matters to you, it matters to us.
Our Communities pool knowledge. Tackle big issues. Make surprising connections.
Our team curates content using hashtags, follows, filters and mutes. The result is an exciting Community debate on the topics that matter to you.
Over 60 hand-built Communities covering everything from Activism to Academia, Breaking News to Biodiversity, Climate Change to Creative Arts.

## Getting Started
All public endpoints comply to the standard Mastodon REST API using HTTP GET requests, there are currently limited plans for accessing authenticated POST requests.

1. Choose an endpoint from https://github.com/newsmast22/mammoth/wiki/Endpoints
2. Choose your prefered coding syntax for making requests (examples provided below for common code)

### Javascript Fetch
```
var requestOptions = {
  method: 'GET',
  redirect: 'follow'
};

fetch("https://backend.newsmast.org/api/v1/timelines/newsmast/public/all_communities?exclude_replies=true", requestOptions)
  .then(response => response.text())
  .then(result => console.log(result))
  .catch(error => console.log('error', error));
```

## Your Feedback Matters

As we continue to enhance Mammoth, your feedback is invaluable. We're committed to providing an outstanding Mastodon experience, and your input helps shape the future of our platform.

## Join Us Today!

Experience the Newsmast Mastodon community like never before. Join MaMouth today and be a part of a dynamic, engaging, and welcoming space.

Happy connecting!