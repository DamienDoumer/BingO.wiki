# Welcome to the BingO wiki!
## This is a small Client library for Microsoft's Cognitive Services Bing Search API
### It's easy to use, and queries images, news, videos... which you can retrieve easily using the SearchResult

`SearchResult result = await BingSearchHelper.Query("Bill Gates",`
                    `new BingQueryParameters(`
                    `apiKey: "APPKEY",`
                    `count: 10,`
                    `offset: 0,`
                    `mkt: "en-us",`
                    `safeSearch: "Moderate")`
                `);`

`Console.WriteLine(result.images.value[0].thumbnailUrl);`