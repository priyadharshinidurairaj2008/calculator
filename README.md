# Ex.No:06 JavaScript Calculator
## Date:09/12/2026
## Reg.no: 26018361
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
    <title>JavaScript Calculator</title>
    <style>
        body {
            background-color: #0f172a;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            font-family: Arial, sans-serif;
            color: white;
        }
        .calculator {
            background-color: #1e293b;
            padding: 20px;
            border-radius: 15px;
            width: 320px;
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.5);
        }
        #display {
            width: 100%;
            height: 60px;
            background-color: #0f172a;
            color: #38bdf8;
            font-size: 28px;
            text-align: right;
            padding: 10px;
            border: 2px solid #334155;
            border-radius: 8px;
            margin-bottom: 15px;
            box-sizing: border-box;
        }
        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
        }
        button {
            height: 55px;
            font-size: 20px;
            font-weight: bold;
            border: none;
            border-radius: 8px;
            background-color: #334155;
            color: white;
            cursor: pointer;
        }
        button:hover { background-color: #475569; }
        .op { background-color: #0284c7; }
        .clear { background-color: #dc2626; }
        .del { background-color: #d97706; }
        .equal { background-color: #16a34a; grid-column: span 2; }
        footer { margin-top: 20px; color: #94a3b8; font-size: 14px; }
    </style>
</head>
<body>

    <h2>JAVASCRIPT CALCULATOR</h2>

    <div class="calculator">
        <input type="text" id="display" readonly placeholder="0">
        <div class="buttons">
            <button class="clear" onclick="clearDisplay()">C</button>
            <button class="del" onclick="deleteLast()">DEL</button>
            <button class="op" onclick="appendValue('/')">/</button>
            <button class="op" onclick="appendValue('*')">*</button>

            <button onclick="appendValue('7')">7</button>
            <button onclick="appendValue('8')">8</button>
            <button onclick="appendValue('9')">9</button>
            <button class="op" onclick="appendValue('-')">-</button>

            <button onclick="appendValue('4')">4</button>
            <button onclick="appendValue('5')">5</button>
            <button onclick="appendValue('6')">6</button>
            <button class="op" onclick="appendValue('+')">+</button>

            <button onclick="appendValue('1')">1</button>
            <button onclick="appendValue('2')">2</button>
            <button onclick="appendValue('3')">3</button>
            <button onclick="appendValue('.')">.</button>

            <button onclick="appendValue('0')">0</button>
            <button class="equal" onclick="calculate()">=</button>
        </div>
    </div>

    <footer>Designed & Developed by <b>PRIYADHARSHINI D</b></footer>

    <script>
        const display = document.getElementById('display');

        function appendValue(val) {
            if (display.value === 'Error' || display.value === 'Cannot divide by 0') {
                display.value = '';
            }
            display.value += val;
        }

        function clearDisplay() {
            display.value = '';
        }

        function deleteLast() {
            display.value = display.value.slice(0, -1);
        }

        function calculate() {
            try {
                if (display.value === '') return;
                let res = eval(display.value);
                if (!isFinite(res) || isNaN(res)) {
                    display.value = 'Cannot divide by 0';
                } else {
                    display.value = res;
                }
            } catch {
                display.value = 'Error';
            }
        }
    </script>

</body>
</html>
~~~

## OUTPUT
<img width="1082" height="351" alt="{2CE138DE-0427-4D7A-AA85-A240D9E80660}" src="https://github.com/user-attachments/assets/64472375-31d2-46ee-b764-976517b89ffb"/>
<img width="1904" height="906" alt="{EB570A74-1763-46FF-9892-69C0725BCB25}" src="https://github.com/user-attachments/assets/ecfecb92-9e82-4715-bd65-f967da62d5f3" />



## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.


