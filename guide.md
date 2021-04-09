## create a flutter project 
https://flutter.dev/docs/get-started/web

## run the project 
-- show picture without cors check

1. flutter run --web-renderer html
2. flutter run -d chrome --web-hostname=127.0.0.1 --web-port=8200

## cookie
1. Must open the withCredentials, This means if the http login api get the token from the backend and returned response header 'Set-Cookie'. It's will automatically setting the cookie value list in the [Application-Storage-Cookies] on the web browser behalf. And after that it will attached this value to the request headers 'Cookie' in each http request.

withCredentials = true;

2. the BaseUrl domain must the same with cors Access-Control-Allow-Credentials param, If not , the 'Set-Cookie' will not store the cookie to the [Application-Storage-Cookies]. 
if localhost and 127.0.0.1 used difference. the cookie will not storage.


## router
 


