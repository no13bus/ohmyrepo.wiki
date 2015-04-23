注意:

http://api.geonames.org/searchJSON?q=Earth&maxRows=1&username=no10bus
这种请求里面返回的数据里面没有 countryCode 这个key。这个使得程序出现了501错误。
{"totalResultsCount":687,"geonames":[{"lng":"0","geonameId":6295630,"name":"Earth","fclName":"parks,area, ...","toponymName":"Earth","countryName":"","fcodeName":"area","adminName1":"","lat":"0","fcl":"L","fcode":"AREA","population":6814400000}]}