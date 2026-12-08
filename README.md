# Ex.No:06 JavaScript Calculator
## Date:08.12.2026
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
```

<!DOCTYPE html>
<html>
<head>
    <title>Simple Calculator</title>

    <style>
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
            border-radius: 15px;
            width: 300px;
            box-shadow: 0 8px 20px rgba(0,0,0,0.4);
        }

        h2 {
            color: white;
            text-align: center;
        }

        #display {
            width: 100%;
            height: 60px;
            box-sizing: border-box;
            margin-bottom: 15px;
            border: none;
            border-radius: 8px;
            background: #eee;
            font-size: 25px;
            text-align: right;
            padding: 10px;
        }

        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
        }

        button {
            height: 55px;
            border: none;
            border-radius: 8px;
            font-size: 20px;
            cursor: pointer;
            background: #444;
            color: white;
        }

        button:hover {
            background: #666;
        }

        .operator {
            background: #ff9500;
        }

        .clear {
            background: #e74c3c;
        }

        .equal {
            background: #27ae60;
            grid-column: span 2;
        }
    </style>
</head>

<body>

    <div class="calculator">

        <h2>Calculator</h2>

        <input type="text" id="display" readonly>

        <div class="buttons">

            <button class="clear" onclick="clearDisplay()">C</button>
            <button onclick="deleteLast()">DEL</button>
            <button class="operator" onclick="appendValue('/')">÷</button>
            <button class="operator" onclick="appendValue('*')">×</button>

            <button onclick="appendValue('7')">7</button>
            <button onclick="appendValue('8')">8</button>
            <button onclick="appendValue('9')">9</button>
            <button class="operator" onclick="appendValue('-')">−</button>

            <button onclick="appendValue('4')">4</button>
            <button onclick="appendValue('5')">5</button>
            <button onclick="appendValue('6')">6</button>
            <button class="operator" onclick="appendValue('+')">+</button>

            <button onclick="appendValue('1')">1</button>
            <button onclick="appendValue('2')">2</button>
            <button onclick="appendValue('3')">3</button>
            <button onclick="appendValue('.')">.</button>

            <button onclick="appendValue('0')">0</button>
            <button class="equal" onclick="calculate()">=</button>

        </div>
    </div>

    <script>

        let display = document.getElementById("display");

        function appendValue(value) {
            if (display.value === "Error") {
                display.value = "";
            }
            display.value += value;
        }

        function clearDisplay() {
            display.value = "";
        }

        function deleteLast() {
            display.value = display.value.slice(0, -1);
        }

        function calculate() {
            try {
                let expression = display.value;

                if (expression === "") {
                    return;
                }

                if (!/^[0-9+\-*/.() ]+$/.test(expression)) {
                    throw new Error("Invalid Input");
                }

                if (/\/\s*0+(?:\.0*)?(?![0-9.])/.test(expression)) {
                    throw new Error("Cannot divide by zero");
                }

                let result = Function(
                    '"use strict"; return (' + expression + ')'
                )();

                if (!Number.isFinite(result)) {
                    throw new Error("Invalid Operation");
                }

                display.value = Number(result.toFixed(10)).toString();

            } catch (error) {
                display.value = "Error";
            }
        }

    </script>

</body>
</html>

```


## OUTPUT
![alt text](<Screenshot 2026-12-08 095514.png>)

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
