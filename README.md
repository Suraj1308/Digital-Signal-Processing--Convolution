# Digital-Signal-Processing--Convolution
## Aim:
                  To perform linear convolution using MAT LAB.
## Software Required:
MATLAB 2024
## Algorithm:
Step 1: Open mat lab. Write the program.

Step 2: Read the first input sequence.

Step 3: Read the second impulse sequence.

Step 4: Plot the input sequences with x-label and y-label with suitable title. 

Step 5: Perform convolution for both the sequences using conv2() function.
  
Step 6: Plot the sequence with x-label and y-label with suitable title

Step 7: Terminate the program.

## PROGRAM: 
```
% Suraj Sharma [212224050052]

clc; % clear screen
clear all; % clear screen
close all; % close all figure windows

% input sequence
% X[n]={2,-1,2.7,2.6,3,6,2,5,-2} h[n]={3,2.5,-4,2.7,-3.5,2,4,1}

a = input("enter the starting x(n)");
x = input("enter the x(n) sequence");
n = a:1:length(x)+a-1;
figure(1);
stem(n,x);
xlabel('time');
ylabel('amplitude');
title('input sequence');

%impulse sequence

b= input('enter the starting h(n)');
y = input('enter the h(n) sequence');
m = b:1:length(y)+b-1;
figure(2);
stem(m,y);
xlabel('time');
ylabel('amplitude');
title('impulse response');

%linear convolution

z = conv2(x,y);
n1 = a+b:1:length(z)+a+b-1;
figure(3);
stem(n1,z);
xlabel('time');
ylabel('amplitude');
title('linear convolution');
```

## OUTPUT:
<img width="690" height="622" alt="WhatsApp Image 2026-12-16 at 9 34 24 AM" src="https://github.com/user-attachments/assets/0dda29f0-1a2e-49f1-a63a-f357bbb61ef0" />


## RESULT:
<img width="1280" height="717" alt="WhatsApp Image 2026-12-16 at 9 35 45 AM" src="https://github.com/user-attachments/assets/cabec106-58f2-4d4f-9a87-49cb095e3d9b" />



