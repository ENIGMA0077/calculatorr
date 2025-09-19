# calculator
[calculator.py](https://github.com/user-attachments/files/22419032/calculator.py)
# calculator.py
print("Oddiy kalkulyator (+, -, *, /)")
while True:
    a = float(input("1-son: "))
    op = input("Amal (+ - * /): ")
    b = float(input("2-son: "))

    if op == '+':
        print("Natija:", a+b)
    elif op == '-':
        print("Natija:", a-b)
    elif op == '*':
        print("Natija:", a*b)
    elif op == '/':
        if b != 0:
            print("Natija:", a/b)
        else:
            print("0 ga bo'lish mumkin emas!")
    else:
        print("Noto'g'ri amal!")

    cont = input("Davom etamizmi? (ha/yo'q): ")
    if cont.lower() != 'ha':
        break
