---
tags:
  - ai
  - genai
---
## First thing even before ai and all ... 

- we are using python in this case 
- so will be using uv as package manager 


### Now first thing is venv : for making each folder independent and complete with it's own package versions and all 

- if we create project using uv and add any lib using it only , venv is managed by uv 

```
uv init folder_name
cd folder_name
uv add groq

( venv automatically handled by uv )
```



### LLM call 101 :-

- api key
- model name 
- messages 
	- role : user , assistant , system
	- content : actual msg





### Response :- 

- choices ( array of ans )
	- what we generally do is select top ans

- usage ( token use )





#### two packages required :- 

- groq
- python-dotenv