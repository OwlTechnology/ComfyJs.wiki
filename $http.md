## $http is used for ajax calls. 

```Javascript
$http({ 
     method: string, 
     url: string, 
     data: string|object, 
     dataType: string, 
     success: function(response: object), 
     error: function(response: object) 
});
```

## $http arguments

###`method`
> Argument used to define type of network request to be made. 

Acceptable Input: `GET`, `PUT`, `POST`, `DELETE` and `JSONP`. 