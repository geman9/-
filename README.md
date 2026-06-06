import pyttsx3
import speech_recognition as sr
import datetime
import wikipedia
import os
import webbrowser
#import openai
#import requests
#import json
from gigachat import GigaChat

# Инициализация синтезатора речи
speech = pyttsx3.init('sapi5')
voices = speech.getProperty('voices')
# голос 0 или 2
speech.setProperty('voice', voices[0].id) 

# Установите ваш API ключ OpenAI из переменной окружения
# ai = openai.OpenAI(api_key="sk-b2e438867bad45daabdce3072896403f", base_url="https://api.deepseek.com")
# openai.api_key = os.getenv("sk-v33j8nB4b48hijF6cocG7vs4goos5b12rUrO0ILgP6Fj91t7")

# GigaChat
giga_client_id = "19b1d9ef-310f-4d6f-88cb-d2219f63074c"
giga_auth_key  = "MTliMWQ5ZWYtMzEwZi00ZDZmLTg4Y2ItZDIyMTlmNjMwNzRjOjgxZTY4OTI2LTY1M2UtNGI0MS1hMzAwLWExMzMyODUzZDhlNw=="
giga_acc_token = ""

giga = GigaChat(
  credentials=giga_auth_key,
  verify_ssl_certs=False,
)

def gigaGetToken():
    response = giga.get_token()
    return response.access_token

def speak(audio):
    """Преобразует текст в речь."""
    speech.say(audio)
    speech.runAndWait()

def wishMe():
    """Приветствие в зависимости от времени суток."""
    hour = int(datetime.datetime.now().hour)
    if hour >= 0 and hour < 12:
        speak("Доброе утро, Герман!")
    elif hour >= 12 and hour < 18:
        speak("Добрый день, Герман!")
    else:
        speak("Добрый вечер, Герман!")
    speak("Я Джарвис. Чем могу вам помочь?")

def takeCommand():
    """Слушает команду пользователя."""
    r = sr.Recognizer()
    with sr.Microphone() as source:
        print("Слушаю...")
        r.pause_threshold = 1
        audio = r.listen(source)

    try:
        print("Распознаю...")
        query = r.recognize_google(audio, language='ru-RU')
        print(f"Вы сказали: {query}\n")

    except Exception as e:
        print("Прошу прощения, Герман, я не понял ваш запрос.")
        return "None"
    return query
"""
def get_oai_response(prompt):
    #Отправляет запрос к модели GPT и возвращает ответ.
    try:
        response = ai.chat.completions.create(
            model="deepseek-chat", # Вы можете выбрать другую модель, например, gpt-3.5-turbo
            messages=[
                {"role": "system", "content": "Ты - Джарвис, вежливый и умный AI-помощник."},
                {"role": "user", "content": prompt}
            ],
            stream=False #если True - делит ответ на куски для постепенного отображения
        )
        return response.choices[0].message.content
    except Exception as e:
        print(f"Ошибка при обращении к ИИ: {e}")
        return "Произошла ошибка при получении ответа от AI. Пожалуйста, попробуйте позже."
"""

def get_giga_response(prompt):
    response = giga.chat(prompt)
    return response.choices[0].message.content

"""
def get_giga_response(prompt):
    # Отправляет запрос к модели GigaChat и возвращает ответ.
    # Настройки подключения Giga_chat
    giga_url = 'https://api.gigachat.ru/v1/completions' # Убедитесь, что адрес правильный!
    headers = {
        'Authorization': 'Bearer YOUR_API_TOKEN',  # замените YOUR_API_TOKEN вашим действительным токеном
        'Content-Type': 'application/json'
    }

    data = {
        "messages": [
            {"role": "system", "content": "Вы общаетесь с продвинутым искусственным интеллектом."},
            {"role": "user", "content": prompt}
        ],
        "max_tokens": 100,
        "temperature": 0.7
    }
 
    response = requests.post(giga_url, headers=headers, data=json.dumps(data))
    
    if response.status_code == 200:
        return response.json()['choices'][0]['message']['content']
    else:
        print(f"Ошибка {response.status_code}: {response.text}")
        return None
"""

# Приветствие
wishMe()

while True:
    query = takeCommand().lower()
    # Логика выполнения команд
    if 'википедия' in query:
        speak('Ищу в Википедии...')
        query = query.replace("википедия", "")
        try:
            results = wikipedia.summary(query, sentences=2, auto_suggest=False, redirect=True)
            speak("Согласно Википедии...")
            print(results)
            speak(results)
        except wikipedia.exceptions.PageError:
            speak("Извините, Герман, я не смог найти информацию по вашему запросу в Википедии.")
        except Exception as e:
            speak("Произошла ошибка при поиске в Википедии.")

    elif 'открой яндекс' in query:
        # Исправленный URL
        webbrowser.open("https://ya.ru")
        speak("Открываю Яндекс, Герман.")

    elif 'открой гугл' in query:
        webbrowser.open("https://www.google.com")
        speak("Открываю Google, Герман.")

    elif 'время' in query:
        strTime = datetime.datetime.now().strftime("%H:%M:%S")
        speak(f"Сейчас {strTime}, Герман.")

    elif 'открой код' in query:
        codePath = "C:\\Users\\Ваш_пользователь\\AppData\\Local\\Programs\\Microsoft VS Code\\Code.exe" 
        if os.path.exists(codePath):
            os.startfile(codePath)
            speak("Открываю Visual Studio Code, Герман.")
        else:
            speak("К сожалению, я не могу найти Visual Studio Code по указанному пути.")

    elif (('выйти' in query) or ('стоп' in query)):
        speak("До свидания, Герман. Удачного дня.")
        break

    elif (('вопрос' in query) or ('ответь' in query)):
        speak("О чем вы хотите спросить")
        print("Джарвис: задайте свой вопрос")
        query = takeCommand().lower()
        if (('отмена' in query) or (('стоп' in query))):
            print("Джарвис: отмена запроса")
        else:
            speak("Обдумываю ваш запрос")
            print("Джарвис: Обдумываю ваш запрос...")
            ai_response = get_giga_response(query)
            if ai_response:
                print(f"Джарвис: {ai_response}")
                speak(ai_response)
    
    elif query != "none":
        speak("Не понял вас..")
            
