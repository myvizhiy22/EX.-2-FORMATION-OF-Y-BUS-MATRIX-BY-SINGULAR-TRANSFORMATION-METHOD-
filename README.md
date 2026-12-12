# EX.-2-FORMATION-OF-Y-BUS-MATRIX-BY-SINGULAR-TRANSFORMATION-METHOD-
# AIM:  
To develop a program to obtain bus admittance matrix for the given power 
system network by singular transformation method.

# SOFTWARE REQUIRED:
MATLAB Software

# THEORY: 
Bus admittance matrix is often used in power system studies. In most of the 
power system studies, it is necessary to form [Y-bus] matrix of the system by considering 
certain power system parameters depending upon the type of analysis. 
For example, in the load flow analysis it is necessary to form [Y-bus] matrix 
without taking into account the generator impedance, transformer impedance must be taken 
into account in addition to the line data. 
In stability analysis, line data, the generator transient reactance, transformer 
impedances and equivalent load impedance are taken into account. 
Y-bus may be formed by singular transformation method only if there is 
mutual coupling between the lines.  

# ALGORITHM: 
1. Start the program. 
2. Initialize the matrix values to zero. 
3. Read the branch elements and nodes. 
4. Check the type of connection between the node and elements to formulate the 
incidence matrix. 
5. Put -1 to element pointing towards the node, put +1 to element pointing away from 
the node and put 0 to element having no connection with the node. 
6. Find the transpose of A-matrix. 
7. Check whether the element is impedance or admittance. 
8. If impedance then convert their value into admittance using appropriate formula. 
9. Form Y-bus primitive matrix by assigning values of branch elements to the diagonal 
of matrix. 
10. Formulate Y-bus using the formula Y-bus= AT*Yprimitive*A. 
11. Print the resultant Y-bus matrix. 
12. Stop the execution.
    
# PROGRAM: 
Formation of Y-bus using Singular transformation method: 
```
clc;
clear;
disp(' --- Y-BUS FORMATION USING SINGULAR TRANSFORMATION METHOD --- ');

% Step 1: Input data

nbus = input('Enter number of buses: ');
nbranch = input('Enter number of branches (lines): ');
% Step 2: Initialize matrices

Z= zeros(nbranch,1); % Line impedances
Y = zeros(nbranch,1); % Line admittances
A = zeros(nbus, nbranch); % Bus incidence matrix

% Step 3: Input line data

for k = 1:nbranch

fprintf('\n --- Branch %d --- \n', k);
fb = input('From bus:');
tb = input('To bus: ');
Z(k) = input('Enter line impedance (Z):');
Y(k)=1/ Z(k); % Convert to admittance
% Step 4: Form incidence matrix A
A(fb,k)=1;

A(tb,k) =- 1;

end

% Step 5: Form branch admittance matrix
Ybranch = diag(Y);
% Step 6: Eliminate reference bus

Ared = A(2:nbus, :); % Remove row for reference bus

% Step 7: Form Y-bus using singular transformation
Ybus = Ared * Ybranch * Ared.';% Step 8: Display results

disp('----------------------');
disp('Bus Incidence Matrix [A]:');
disp(A);

disp('Branch Admittance Matrix [Ybranch]:');
disp(Ybranch);
disp('Reduced Incidence Matrix [Ared]:');
disp(Ared);
disp('------------------');
disp('Y-Bus Matrix (in per unit):');
disp(Ybus);
disp('-----------------------------');
```
# OUTPUT:
<img width="1157" height="737" alt="image" src="https://github.com/user-attachments/assets/f9458af9-a09e-4a1c-81c4-9095076c4800" />

# RESULT:
Thus, the MATLAB program for the formation of the bus admittance matrix (Y-bus) using the singular transformation method was successfully developed and executed, and the resultant Y-bus matrix was obtained using the relation
