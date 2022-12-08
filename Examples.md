# Basic examples

**Task:**
> Get a list of genes associated with a disease "Lipodystrophy, familial partial"

## JavaScript

```
let xhr = new XMLHttpRequest();
xhr.open('GET', 'https://open-genes.com/api/gene/search?byDiseases=43');
xhr.send();

xhr.onload = function() {
    // get the response data
    let responseData = JSON.parse(xhr.response);

    // do something with the response data
    // e.g. loop through the response data and log the gene names
    responseData.forEach(gene => {
        console.log(gene.symbol);
    });
}
```

```
fetch("https://open-genes.com/api/gene/search?byDiseases=43",
  {
    "headers": {
      "accept": "application/json",
      "content-type": "application/json",
      "sec-fetch-site": "same-origin"
    },
    "method": "GET",
    "mode": "cors"
  })
  .then(response => response.json())
  .then(data => {
    data.forEach(gene => {
      console.log(gene.symbol);
    });
  });
```

## Python

```
import requests

result = requests.get("https://open-genes.com/api/gene/search").json()
for item in result['items']:
    print(item['gene']['symbol'])
```

## R

```
install.packages("httr")
library(httr)

endpoint <- "https://open-genes.com/api/gene/search"
params <- list(
  byDiseases = 43
)

res <- GET(url = endpoint, query = params)
res_json <- content(res, "parsed")

for (i in 1:length(res_json$items)) {
  print(res_json$items[[i]]$gene$symbol)
}
```