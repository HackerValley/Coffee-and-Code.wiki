<!DOCTYPE html>
<html>
    <head>
        <script src="jquery.js"></script>
    </head>
    <body>
        <div>
            <button class='num'>1</button>
            <button class='num'>2</button>
            <button class='num'>3</button>
            <button class='num'>4</button>
            <button class='num'>5</button>
            <button class='num'>6</button>
            <button class='num'>7</button>
            <button class='num'>8</button>
            <button class='num'>9</button>
            <button class='num'>0</button>
        </div>
        <div>
            <button class='cal'>+</button>
            <button class='cal'>-</button>
            <button class='cal'>*</button>
            <button class='cal'>/</button>
            <button class='cal'>=</button>

            <button class='cancel'>c</button>
        </div>
        <div id="result">0</div>

        <script>
            var cache = '';

            var stack = {
                front: '',
                back: ''
            };

            var cal = {
                front: '',
                back: ''
            };



            $('.num').click(function () {
                cache += this.innerHTML;
                $('#result').html(cache);
            });

            $('.cal').click(function () {
                if (cal.front === '') {
                    cal.front = this.innerHTML;
                } else if (cal.back === '') {
                    cal.back = this.innerHTML;
                } else {
                    cal.front = cal.back;
                    cal.back = this.innerHTML;
                }

                if (stack.front === '') {
                    stack.front = Number(cache);
                } else {
                    stack.back = Number(cache);
                    if (cal.front === '+') {
                        stack.front += stack.back;
                    } else if (cal.front === '-') {
                        stack.front -= stack.back;
                    } else if (cal.front === '*') {
                        stack.front *= stack.back;
                    } else if (cal.front === '/') {
                        stack.front /= stack.back;
                    }
                    $('#result').html(stack.front);
                }

                cache = '';
                console.log(stack);
                console.log(cal);
            });

            $('.cancel').click(function () {
                stack.front = '';
                stack.back = '';
                cal.front = '';
                cal.back = '';
                $('#result').html(0)
            });
        </script>
    </body>
</html>