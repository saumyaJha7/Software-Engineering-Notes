---
tags:
  - sd
  - hands-on
  - design
---

- get long url
- apply some logic
- shorten it 
- store that in db 

- when someone visits that url 
- check db , get original url 
- redirect the user 

- also admin panel for stats
- so add one broker with server
- new url or url p hi kitna traffic etc sb note krne ke liye 
- async rkha coz turant na ho chalega main objective redirect wala hona chahiye turant 



- cache lgega coz static data hi hai 
- can go with lazy population 

- both main n cache db should be sharded
- coz faster access chahiye 
- main db ke liye , pg would be good



![url_shortener.png](../../../../excalidraw/url_shortener.png)



- fsdf


![url_shortener_1.png](../../../../excalidraw/url_shortener_1.png)
![url_shortener_2.png](../../../../excalidraw/url_shortener_2.png)

- in third step we are doing encryption not encoding ( one way only )
- and storing map list 

![url_shortener_3.png](../../../../excalidraw/url_shortener_3.png)

- user stored some url in db
- db gave us unique id
- let say 79 
- we will make the url as "our.url/79"
- but will encrypt this 79 and get some bit code 
- and will show user "our.url/bp" 
- now when user will ask for /bp , we will check the map 
- get the actual url and redirect it 

![url_shortener_4.png](../../../../excalidraw/url_shortener_4.png)
![url_shortener_5.png](../../../../excalidraw/url_shortener_5.png)
![url_shortener_6.png](../../../../excalidraw/url_shortener_6.png)
![url_shortener_7.png](../../../../excalidraw/url_shortener_7.png)
![url_shortener_8.png](../../../../excalidraw/url_shortener_8.png)
![url_shortener_9.png](../../../../excalidraw/url_shortener_9.png)
![url_shortener_10.png](../../../../excalidraw/url_shortener_10.png)
![url_shortener_11.png](../../../../excalidraw/url_shortener_11.png)
![url_shortener_12.png](../../../../excalidraw/url_shortener_12.png)
![url_shortener_13.png](../../../../excalidraw/url_shortener_13.png)
![url_shortener_14.png](../../../../excalidraw/url_shortener_14.png)
![url_shortener_15.png](../../../../excalidraw/url_shortener_15.png)
![url_shortener_16.png](../../../../excalidraw/url_shortener_16.png)
![url_shortener_17.png](../../../../excalidraw/url_shortener_17.png)
![url_shortener_18.png](../../../../excalidraw/url_shortener_18.png)

