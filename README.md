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
% Pradhagini A [212224050031]

clc; % clear screen
clear all; % clear screen
close all; % close all figure windows

% input sequence
% X[n]={6,2, 4,2.6,3,-4} h[n]={4.6,-5,2.3,3.5,-3.1,6}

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
<img width="1605" height="955" alt="image" src="https://github.com/user-attachments/assets/f622ec9f-f658-4275-bc66-da9c8937f089" />

## RESULT:
<img width="1600" height="816" alt="image" src="https://github.com/user-attachments/assets/c36ef5fd-c502-4403-8d63-70ad475f0d67" />
