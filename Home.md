import java.util.Scanner;

public class Main {

    public static void main(String[] args) {

    int sicaklik;

    Scanner input= new Scanner(System.in);
        System.out.println("Sıcaklık değerini giriniz:");
        sicaklik=input.nextInt();

        if (sicaklik<0){
            System.out.println("Evde film izleyebilirsiniz");
        }
        else if (sicaklik >=0 && sicaklik <=25) {
            if (sicaklik <= 10) {
                System.out.println("Sinemaya gidebilirsiniz");
            }
            if (sicaklik <= 20) {
                System.out.println("Deniz kenarına gidebilirsiniz");
            }
        else {
                System.out.println("Yüzmeye gidebilirsiniz");
            }

        }
    }
}