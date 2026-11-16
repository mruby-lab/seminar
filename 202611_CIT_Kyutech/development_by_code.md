# Using VS Code

## Setup

- Add `matsudai.kaniburner` extension in VS Code

![Add extension](image.png)

- Make sure `Kaniburner` icon at left side

![Kaniburner](image-1.png)

## Sample Program

- Write your code, e.g. 'main.rb'
```Ruby
led = GPIO.new(13, GPIO::OUT)

loop do
  puts "0"
  led.write 0
  sleep 1
  puts "1"
  led.write 1
  sleep 1
end
```
- Add your ruby file into Task

![Add Task](image-2.png)

- Configure serial port `Port` and `Baud`=19200

![Config serial port](image-4.png)

- Connect to microcontroller, push connect icon, then RESET button on microcontroller

![connect](image-6.png)

- And Compile&Write, then Execute

![alt text](image-7.png)

