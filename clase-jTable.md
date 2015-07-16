 JTable es una herramienta visual de Java que sirve para poder dibujar tablas, con sus respectivas filas y columnas en donde puedes ingresar el dato que tu desees, como por ejemplo: tu nombre, tu rut, tu apellido, entre otros.

  Para poder usar bien la herramienta JTable, es necesario trabajar con otras herramientas que están vinculadas a su desarrollo, para poder así tener un mejor funcionamiento en el momento de implementar una tabla. Estas herramientas son:

1.- DefaultTableModel
2.- JScrollPane
3.- JFrame
4.- JPanel
5.- awt(abstract windows toolkit o herramienta de ventana abstracta)

  **El DefaultTableModel** es una clase que implementa TableModel que contiene todos los métodos necesarios para modificar datos en su interior, añadir filas o columnas y darle a cada columna el nombre que se desee. Para utilizar DefaultTableModel debemos importarla y luego declararla para luego poder usar la clase JTable, un ejemplo es:

import javax.swing.JTable;
import javax.swing.table.DefaultTableModel;

DefaultTableModel modelo = new DefaultTableModel();
JTable tabla = new JTable (modelo);

  La siguiente herramienta es el **JScrollPane**, es una clase importada en swing que permite asociarle una pequeña vista o ventana deslizable o corrediza, que permite solo que se vea una parte de dicho complemento en la tabla. Para poder usarlo, importamos la clase y luego la declaramos, un ejemplo sería:

import javax.swing.JTable;
import javax.swing.table.DefaultTableModel;
import javax.swing.JScrollPane;

DefaultTableModel modelo = new DefaultTableModel();
JTable tabla = new JTable (modelo);
JSrollPane scrollpane = new JScrollPane(tabla);

 ** Un JFrame** es una clase que implementa como una instancia un frame que es una ventana con decoraciones, tales como: bordes, títulos y botones(íconos y para cerrar la ventana). Para poder utilizar esta herramienta hacemos los siguiente:

import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

public class HolaMundo{
 public static void main(String [] args){
      JFrame frame = new JFrame("HolaMundoSwing");
      ......
      frame.pack();
      frame.setVisible(true);
   }
}

** Un JPanel** es un contenedor ligero genérico que tiene la finalidad de "caja" donde tu puedes ir insertando cosas y así puedes manejarlos como una agrupación. Un ejemplo donde se implementa esta herramienta es:

import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
public class PanelSolo {
 public static void main(String[] args) {
        JFrame f = new JFrame("Ejemplo");
    f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
  
        Panel p0 = new Panel();
      Panel p1 = new Panel();
        Panel p2 = new Panel();
        Panel p3 = new Panel();
        Panel p4 = new Panel();
        f.add(p0,"North");
       f.add(p1,"West");
        f.add(p2,"South");
      f.add(p3,"Center");
        f.add(p4,"East");
  
        // Coloreo para distinguir los paneles.
  
        p0.setBackground(Color.blue);
        p3.setBackground(Color.white);
        p4.setBackground(Color.red);

        f.pack();
        f.setVisible(true);
   }
}

  Por último esta **el paquete awt**(abstract windows toolkit o herramienta de ventana abstracta), es un kit de herramientas de gráficos, interfaz de usuario, y sistema de ventanas independientes de la plataforma de Java.