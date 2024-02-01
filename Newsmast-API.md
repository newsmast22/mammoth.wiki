# Interrogating Newsmast Mastodon API Instructions

## Overview

These instructions guide you on how to interrogate the Newsmast Mastodon API for use in this GitHub repository. Follow these steps to access and integrate data from the Mastodon instance into your project.

## Steps

1. **API Documentation:**
   - Review the API documentation to understand available endpoints, request methods, and required parameters. Documentation is typically available on the Mastodon API provider's website https://docs.joinmastodon.org/client/intro/.

2. **Integration Code:**
   - Navigate to the relevant section of your project where you want to integrate the API data.
   - Use the programming language of your choice to write code that interacts with the API. You may use libraries like `axios`, `fetch`, or others.

5. **API Request Example:**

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

### Python http.client
```
import http.client

conn = http.client.HTTPSConnection("backend.newsmast.org")
payload = ''
headers = {}
conn.request("GET", "/api/v1/timelines/newsmast/public/all_communities?exclude_replies=true", payload, headers)
res = conn.getresponse()
data = res.read()
print(data.decode("utf-8"))
```

### NodeJs Axios
```
const axios = require('axios');

let config = {
  method: 'get',
  maxBodyLength: Infinity,
  url: 'https://backend.newsmast.org/api/v1/timelines/newsmast/public/all_communities?exclude_replies=true',
  headers: { }
};

axios.request(config)
.then((response) => {
  console.log(JSON.stringify(response.data));
})
.catch((error) => {
  console.log(error);
});
```

### cURL
```
curl --location 'https://backend.newsmast.org/api/v1/timelines/newsmast/public/all_communities?exclude_replies=true'
```

### PHP cURL
```
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
    CURLOPT_URL => 'https://backend.newsmast.org/api/v1/timelines/newsmast/public/all_communities?exclude_replies=true',
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_ENCODING => '',
    CURLOPT_MAXREDIRS => 10,
    CURLOPT_TIMEOUT => 30,
    CURLOPT_FOLLOWLOCATION => false,
    CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
    CURLOPT_CUSTOMREQUEST => 'GET',
));

$response = curl_exec($curl);

curl_close($curl);
echo $response;

```



6. **Testing:**
   - Test your API integration to ensure it fetches data as expected. Handle errors gracefully and consider implementing retries if necessary.

7. **Documentation Update:**
   - Update your project's documentation to include details about the API integration. Include information about the purpose of the integration, data formats, and any specific considerations.

8. **Commit and Push:**
   - Once you're satisfied with the integration, commit your changes and push them to your GitHub repository.

9. **Continuous Integration (Optional):**
   - If you have a continuous integration workflow, ensure it runs tests on your API integration code.

## Conclusion

If you encounter any issues or have questions, refer to the Mastodon API documentation https://docs.joinmastodon.org/client/intro/ or raise any issues in this repository.
