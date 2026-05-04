
# 🌦️ Smart Task Manager

## ▶️ How to Run the App

1. Open the project in your IDE (e.g., IntelliJ or VS Code).
2. Make sure you have **Java (JDK 17+)** installed.
3. Add the **Project Reactor library** (reactor-core).
4. Run the main file:

   ```
   taskmanager.MainApp
   ```

---

## 🔑 Where to Put the API Key

1. Get your API key from: https://openweathermap.org/api
2. Open `MainApp.java`
3. Replace the placeholder with your key:

```java
TaskManager tm = TaskManager.builder()
    .withWeatherApiKey("YOUR_API_KEY_HERE")
    .build();
```

---

## 💻 Example Usage of TaskManager

```java
TaskManager tm = TaskManager.builder()
    .withWeatherApiKey("YOUR_API_KEY")
    .build();

Task task = new Task(
    "task-001",
    "Morning Walk",
    java.time.LocalDateTime.now().plusHours(2),
    true
);

tm.addTask(task);

// Fetch weather
tm.fetchWeather("Jeddah")
  .subscribe(forecast -> {
      System.out.println("Temp: " + forecast.getTemperatureCelsius());
  });
```

---

## 📌 Notes

* If you see **401 error**, your API key is invalid or not activated yet.
* Wait a few minutes after generating the key before using it.
