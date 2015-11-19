```java
package Janela;

import javax.swing.*;
public class Janela16 extends JFrame{
    private JTextField textfield1;
    private JTextArea textarea1;
    public Janela16() {
        setLayout(null);
        textfield1=new JTextField();
        textfield1.setBounds(10,10,200,30);
        add(textfield1);
        textarea1=new JTextArea();
        textarea1.setBounds(10,50,400,300);
        add(textarea1);
    }

    public static void main(String[] ar) {
        Janela16 formulario1=new Janela16();
        formulario1.setBounds(0,0,540,400);
        formulario1.setVisible(true);
    }    
}
```