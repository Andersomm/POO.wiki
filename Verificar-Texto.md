```java
package Janela;

import javax.swing.*;
import java.awt.event.*;
public class Janela17 extends JFrame implements ActionListener{
    private JScrollPane scrollpane1;
    private JTextArea textarea1;
    private JButton boton1;
    public Janela17() {
        setLayout(null);
        textarea1=new JTextArea();
        scrollpane1=new JScrollPane(textarea1);
        scrollpane1.setBounds(10,10,300,200);
        add(scrollpane1);
        boton1=new JButton("Verificar");
        boton1.setBounds(10,260,100,30);
        add(boton1);
        boton1.addActionListener(this);
    }
    
    public void actionPerformed(ActionEvent e) {
        if (e.getSource()==boton1) {
            String texto=textarea1.getText();
            if (texto.indexOf("Brasil")!=-1) {
                setTitle("O texto contém \"Brasil\"");
            } else {
                setTitle("O texto não contém \"Brasil\"");            
            }
        }
    }
    
    public static void main(String[] ar) {
        Janela17 formulario1=new Janela17();
        formulario1.setBounds(0,0,400,380);
        formulario1.setVisible(true);
    }        
}
```