Welcome to the create-an-AI- wiki!
                    engine = pyttsx3.init()

def speak(text):
    engine.say(text)
    engine.runAndWait()
def listen():
    recognizer = sr.Recognizer()
    with sr.Microphone() as source:
        print("Listening...")
        audio = recognizer.listen(source)
    try:
        command = recognizer.recognize_google(audio)
        print(f"You said: {command}")
        return command.lower()
    except sr.UnknownValueError:
        speak("Sorry, I did not understand that.")
        return ""
    except sr.RequestError:
        speak("Sorry, my speech service is down.")
        return ""
def get_weather(city):
    api_key = 'your_openweathermap_api_key'
    base_url = f"http://api.openweathermap.org/data/2.5/weather?q={city}&appid={api_key}&units=metric"
    response = requests.get(base_url)
    data = response.json()
    if data["cod"] != "404":
        main = data["main"]
        weather = data["weather"][0]
        temperature = main["temp"]
        description = weather["description"]
        weather_info = f"The temperature in {city} is {temperature}°C with {description}."
        speak(weather_info)
    else:
        speak("City not found.")
def set_reminder(reminder, seconds):
    speak(f"Setting a reminder for {reminder} in {seconds} seconds.")
    time.sleep(seconds)
    speak(f"Reminder: {reminder}")
def main():
    speak("How can I assist you?")
    while True:
        command = listen()
        if "weather" in command:
            speak("Which city?")
            city = listen()
            if city:
                get_weather(city)
        elif "reminder" in command:
            speak("What should I remind you about?")
            reminder = listen()
            speak("In how many seconds?")
            try:
                seconds = int(listen())
                set_reminder(reminder, seconds)
            except ValueError:
                speak("I didn't understand the time duration.")
        elif "exit" in command or "stop" in command:
            speak("Goodbye!")
            break
        else:
            speak("Sorry, I can't do that yet.")
if __name__ == "__main__":
    main()
