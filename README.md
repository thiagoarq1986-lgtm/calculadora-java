# calculadora-java
criação da calculada
import java.util.Scanner;

public class CalculadoraOperadores {
    public static void main(String[] args) {
        
        Scanner scanner = new Scanner(System.in);
        
        // Entrada de dados
        System.out.print("Digite o primeiro número: ");
        double num1 = scanner.nextDouble();
        
        System.out.print("Digite o segundo número: ");
        double num2 = scanner.nextDouble();
        
        // Operações
        double soma = num1 + num2;
        double subtracao = num1 - num2;
        double multiplicacao = num1 * num2;
        double divisao = num1 / num2;
        double resto = num1 % num2;
        
        // Saída
        System.out.println("\n===== RESULTADOS =====");
        System.out.println("Soma: " + soma);
        System.out.println("Subtração: " + subtracao);
        System.out.println("Multiplicação: " + multiplicacao);
        System.out.println("Divisão: " + divisao);
        System.out.println("Resto (módulo): " + resto);
        
        scanner.close();
    }
}
