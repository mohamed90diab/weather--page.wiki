Welcome to the weather--page wiki!
<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>حالة الطقس في مصر</title>
    <style>
        body {
            font-family: 'Arial', sans-serif;
            margin: 0;
            padding: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            background: url('default-weather.jpg') no-repeat center center fixed;
            background-size: cover;
            color: #fff;
            transition: background 0.5s;
        }

        h1 {
            font-size: 2.5em;
            margin-bottom: 20px;
        }

        .weather-container {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            max-width: 1200px;
            margin: 20px auto;
        }

        .weather-card {
            background-color: rgba(0, 0, 0, 0.7);
            border-radius: 15px;
            padding: 20px;
            margin: 10px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
            text-align: center;
            width: 250px;
            transition: transform 0.3s ease;
        }

        .weather-card:hover {
            transform: scale(1.05);
        }

        h2 {
            font-size: 1.5em;
            margin-bottom: 10px;
        }

        p {
            font-size: 1.2em;
            margin: 5px 0;
        }

        .sunny {
            background: url('sunny.jpg') no-repeat center center fixed;
            background-size: cover;
        }

        .rainy {
            background: url('rainy.jpg') no-repeat center center fixed;
            background-size: cover;
        }

        .cloudy {
            background: url('cloudy.jpg') no-repeat center center fixed;
            background-size: cover;
        }
    </style>
</head>
<body>
    <h1>حالة الطقس في محافظات مصر</h1>
    <div id="weather-container" class="weather-container"></div>

    <script>
        const apiKey = '50a559bdb9284a6898f30705242110';  // مفتاح API الخاص بك
        const cities = ['Cairo', 'Alexandria', 'Aswan', 'Luxor', 'Mansoura', 'Hurghada', 'Sharm El-Sheikh'];

        cities.forEach(city => {
            fetch(`https://api.weatherapi.com/v1/current.json?key=${apiKey}&q=${city}&lang=ar`)
                .then(response => response.json())
                .then(data => {
                    const weatherContainer = document.getElementById('weather-container');
                    const weatherCard = document.createElement('div');
                    weatherCard.classList.add('weather-card');

                    weatherCard.innerHTML = `
                        <h2>${data.location.name}</h2>
                        <p>درجة الحرارة: ${data.current.temp_c}°C</p>
                        <p>الأمطار المحتملة: ${data.current.precip_mm} مم</p>
                        <p>الرياح: ${data.current.wind_kph} كم/س</p>
                        <p>الرطوبة: ${data.current.humidity}%</p>
                    `;

                    weatherContainer.appendChild(weatherCard);

                    // تغيير الخلفية بناءً على حالة الطقس
                    const condition = data.current.condition.text.toLowerCase();
                    if (condition.includes('rain')) {
                        document.body.classList.add('rainy');
                    } else if (condition.includes('sunny')) {
                        document.body.classList.add('sunny');
                    } else if (condition.includes('cloud')) {
                        document.body.classList.add('cloudy');
                    } else {
                        document.body.style.background = "url('default-weather.jpg') no-repeat center center fixed";
                        document.body.style.backgroundSize = "cover";
                    }
                })
                .catch(error => console.error('Error:', error));
        });
    </script>
</body>
</html>