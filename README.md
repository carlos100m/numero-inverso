# numero-inverso
Programa en Phyton para separar e invertir un numero de 4 digitos

# Analisis

### Variable de Entrada
- n: Numero base de 4 digitos 

### Procesamiento
- r1: Cuarto/ultimo digito
- r2: Tercer digito
- r3: Segundo digito
- r4: Primer digito
- ni: Numero invertido

r4 = n%10
r3 = (n//10)%10
r2 = (n//100)%10
r1 = (n//1000)%10

$ni = r4*1000 + r3*100 + r2*10 + r1$

## Diseño 
![Diagrama de Flujo](diagrama.png)




