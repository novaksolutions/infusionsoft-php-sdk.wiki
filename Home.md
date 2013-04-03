# April 3rd
* We've added support for limited testing with mocks.
* We've updated the field lists for each object to be the latest and greatest.
* We've added a few more character replacements to the xmlrpc filter to handle some single quote issues we've seen.
* Improved Error Handling, auto retry for safe calls when throttled, connection fails, or errors are returned...  Next improvement will be to auto-retry for all calls when we KNOW the request failed.
