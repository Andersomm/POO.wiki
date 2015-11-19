```java
package Janela;
import javax.swing.*;

import java.awt.event.*;
public class Janela12 extends JFrame implements ActionListener {
    private JCheckBox check1,check2,check3;
    private JButton botao1;
    public Janela12() {
        setLayout(null);
        check1=new JCheckBox("Chrome");
        check1.setBounds(10,10,150,30);
        add(check1);
        check2=new JCheckBox("FireFox");
        check2.setBounds(10,50,150,30);      
        add(check2);
        check3=new JCheckBox("IE");
        check3.setBounds(10,90,150,30);        
        add(check3);               
        botao1=new JButton("Confirmar");
        botao1.setBounds(10,140,100,30);
        botao1.addActionListener(this);
        add(botao1);
    }
    
    public void actionPerformed(ActionEvent e) {
        if (e.getSource()==botao1) {
            String cad="";
            if (check1.isSelected()==true) {
                cad=cad+"Chrome-";
            }
            if (check2.isSelected()==true) {
                cad=cad+"FireFox-";
            }
            if (check3.isSelected()==true) {
                cad=cad+"IE-";
            }
            setTitle(cad);        	
        }
    }
    public static void main(String[] ar) {
    	Janela12 formulario1=new Janela12();
        formulario1.setBounds(0,0,350,230);
        formulario1.setVisible(true);
    } 	
}
```