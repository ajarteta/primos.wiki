Welcome to the primos wiki!





/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package primos_hilos;

/**
 *
 * @author G40
 */
public class Arreglos {

    private String hilo;
    public  int[] Arreglos(int a){
        int num[]=new int [a];   
        Hilos h;   

        for(int i=0;i<num.length;i++){
         h = new Hilos(hilo+""+i, i);   
        h.start();
        }
        return num;
    }
}





/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package primos_hilos;

import java.util.Scanner;

/**
 *
 * @author G40
 */
public class Primos_Hilos {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        int n;
        Scanner sc = new Scanner(System.in);
        n = sc.nextInt();
        for (int i = 0; i < n; i++) {
         int num[]=arreglo(5);

        }
        
    }
    
}





/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package primos_hilos;

/**
 *
 * @author G40
 */
public class Operaciones {

    public int n;
    public int m = 5;

    public void operacion(int n) {
        for (int i = 0; i < m; i++) {
            System.out.println(n + i);
        }
    }
}




/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package primos_hilos;

/**
 *
 * @author G40
 */
public class Hilos extends Thread {

    private String nombre;
    private int cont = 0;
    Operaciones hilo = new Operaciones();

    public Hilos(String nombre, int cont) {
        this.nombre = nombre;
        this.cont = cont;
    }

    public void run() {
        try {
            sleep(1000);
        } catch (InterruptedException e) {
            ;
        }
        hilo.operacion(cont);
    }
}
