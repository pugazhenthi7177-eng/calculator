# Ex.No:06 JavaScript Calculator
## Date:5/12/2026
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
~~~

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Calculator</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #667eea, #764ba2);
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }

        .calculator {
            background: #222;
            padding: 25px;
            border-radius: 20px;
            width: 345px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.4);
        }

        .display {
            background: #eee;
            color: #222;
            height: 95px;
            border-radius: 10px;
            margin-bottom: 20px;
            padding: 10px;
            text-align: right;
            overflow: hidden;
        }

        #input {
            font-size: 20px;
            min-height: 28px;
        }

        #result {
            font-size: 30px;
            font-weight: bold;
        }

        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
        }

        button {
            height: 65px;
            border: none;
            border-radius: 10px;
            font-size: 22px;
            cursor: pointer;
            background: #444;
            color: white;
            transition: 0.2s;
        }

        button:hover {
            background: #666;
        }

        button:active {
            transform: scale(0.95);
        }

        .operator {
            background: #ff9800;
        }

        .operator:hover {
            background: #e68900;
        }

        .clear {
            background: #e53935;
        }

        .clear:hover {
            background: #c62828;
        }

        .equal {
            background: #2196f3;
        }

        .equal:hover {
            background: #1976d2;
        }

        .zero {
            grid-column: span 2;
        }

    </style>
</head>

<body>

    <div class="calculator">

        <div class="display">
            <div id="input">0</div>
            <div id="result">0</div>
        </div>

        <div class="buttons">

            <button class="clear" onclick="clearAll()">C</button>
            <button onclick="deleteLast()">DEL</button>
            <button class="operator" onclick="appendOperator('/')">&divide;</button>
            <button class="operator" onclick="appendOperator('*')">&times;</button>

            <button onclick="appendNumber('7')">7</button>
            <button onclick="appendNumber('8')">8</button>
            <button onclick="appendNumber('9')">9</button>
            <button class="operator" onclick="appendOperator('-')">&minus;</button>

            <button onclick="appendNumber('4')">4</button>
            <button onclick="appendNumber('5')">5</button>
            <button onclick="appendNumber('6')">6</button>
            <button class="operator" onclick="appendOperator('+')">+</button>

            <button onclick="appendNumber('1')">1</button>
            <button onclick="appendNumber('2')">2</button>
            <button onclick="appendNumber('3')">3</button>
            <button class="equal" onclick="calculate()">=</button>

            <button class="zero" onclick="appendNumber('0')">0</button>
            <button onclick="appendNumber('.')">.</button>

        </div>

    </div>

    <script>

        let expression = "";

        function updateDisplay() {
            document.getElementById("input").innerText =
                expression.replace(/\*/g, "×")
                          .replace(/\//g, "÷")
                          .replace(/-/g, "−") || "0";
        }

        function appendNumber(num) {

            if (num === ".") {

                let current = expression.split(/[+\-*/]/).pop();

                if (current.includes(".")) {
                    return;
                }

                if (current === "") {
                    expression += "0";
                }
            }

            expression += num;
            updateDisplay();
        }

        function appendOperator(op) {

            if (expression === "") {
                return;
            }

            if (/[+\-*/]$/.test(expression)) {
                expression = expression.slice(0, -1);
            }

            expression += op;
            updateDisplay();
        }

        function clearAll() {

            expression = "";

            document.getElementById("input").innerText = "0";
            document.getElementById("result").innerText = "0";
        }

        function deleteLast() {

            expression = expression.slice(0, -1);

            updateDisplay();
        }

        function calculate() {

            try {

                if (!expression || /[+\-*/.]$/.test(expression)) {
                    throw new Error("Invalid input");
                }

                let result = Function(
                    '"use strict"; return (' + expression + ')'
                )();

                if (!Number.isFinite(result)) {
                    throw new Error("Invalid calculation");
                }

                document.getElementById("result").innerText =
                    Number(result.toFixed(10));

            }

            catch (error) {

                document.getElementById("result").innerText = "Error";

            }
        }

    </script>

</body>
</html>
~~~


## OUTPUT
![alt text](<Screenshot (94).png>)


![alt text](<Screenshot (93).png>)


![alt text](<Screenshot (92).png>)

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
