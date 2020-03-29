用flask框架簡單架了一個web app來跟heroku連，
heroku要怎麼知道我這個app是什麼語言呢?

ps.如果是nodejs，他會預設用npm start來跑app，
那python呢?
關於build python的說明
https://elements.heroku.com/buildpacks/heroku/heroku-buildpack-python
反正基本就是要有requirements.txt 跟 app.py

heruko遇到問題是類似這個
https://stackoverflow.com/questions/40417951/heroku-application-error-python-flask/55680654

算了先用ngrok吧
教學
https://qiu-yan-ming.gitbook.io/python-chatbot/shi-yong-line-bot-sdk

python的verify webhook一直404，
要找為什麼