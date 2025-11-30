<!DOCTYPE html>
<html>
<head>
    <title>Квадраты чисел</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 500px;
            margin: 50px auto;
            padding: 20px;
        }
        .container {
            background: #f5f5f5;
            padding: 30px;
            border-radius: 8px;
            text-align: center;
        }
        .input-group {
            display: flex;
            flex-direction: column;
            gap: 10px;
            margin-bottom: 20px;
        }
        input {
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 16px;
        }
        button {
            padding: 12px 24px;
            background: #007bff;
            color: white;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 16px;
        }
        .result {
            margin-top: 20px;
            padding: 20px;
            border-radius: 4px;
            font-weight: bold;
            font-size: 18px;
            color: #000000;
            min-height: 20px;
            text-align: left;
        }
        .original-number {
            color: #007bff;
        }
        .squared-number {
            color: #35c628;
        }
        .no-numbers {
            color: #b92119;
            text-align: center;
        }
        .number-pair {
            display: flex;
            justify-content: space-between;
            margin: 8px 0;
            padding: 5px;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Квадраты чисел</h1>
        <div class="input-group">
            <input type="text" id="arrayInput" placeholder='Введите числа через запятую (например: 1, 2, 3, 4, 5)'>
            <button onclick="calculateSquares()">Вычислить квадраты</button>
        </div>
        <div id="result" class="result"></div>
    </div>

    <script>
        function squareNumbers(array) {
            return array.map(num => num * num);
        }

        // Функция для преобразования строки в массив чисел
        function parseArrayFromString(str) {
            return str.split(',').map(item => {
                let value = item.trim();
                return Number(value);
            }).filter(num => !isNaN(num));
        }

        function calculateSquares() {
            const arrayInput = document.getElementById('arrayInput');
            const resultDiv = document.getElementById('result');
            
            const arrayString = arrayInput.value;
            
            if (!arrayString) {
                resultDiv.innerHTML = '<div class="no-numbers">Введите числа</div>';
                return;
            }
            
            try {
                // Парсим массив из строки
                const array = parseArrayFromString(arrayString);
                
                if (array.length === 0) {
                    resultDiv.innerHTML = '<div class="no-numbers">Не найдено чисел для вычисления</div>';
                    return;
                }
                
                const squaredNumbers = squareNumbers(array);
                
                resultDiv.innerHTML = '<strong>Исходные числа → Квадраты:</strong><br>' + 
                    array.map((num, index) => 
                        `<div class="number-pair">
                            <span class="original-number">${num}</span> 
                            <span>→</span>
                            <span class="squared-number">${squaredNumbers[index]}</span>
                        </div>`
                    ).join('');
                
            } catch (error) {
                resultDiv.innerHTML = '<div class="no-numbers">Ошибка: неверный формат чисел</div>';
            }
        }
    </script>
</body>
</html>
