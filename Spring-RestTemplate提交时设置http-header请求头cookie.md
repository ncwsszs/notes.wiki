参考自：_https://blog.csdn.net/smilefyx/article/details/79006324_

代码：
```jsx
HttpHeaders headers = new HttpHeaders();
List<String> cookies = new ArrayList<>();
cookies.add("JSESSIONID=" + request.getRequestedSessionId());
headers.put(HttpHeaders.COOKIE, cookies);
HttpEntity request1 = new HttpEntity(null, headers);
String results = restTemplate.postForObject("http://cczu-gateway/getuser", request1, String.class);
JSONObject user = JSONObject.parseObject(results);
String userid = user.getString("userid");
```