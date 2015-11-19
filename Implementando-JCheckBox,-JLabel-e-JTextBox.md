```java
package Janela;

import javax.swing.*;
import javax.swing.event.*;
import java.awt.event.*;
public class Janela11 extends JFrame implements ActionListener, ChangeListener{
    private JLabel label1;
    private JCheckBox check1;
    private JButton botao1;
    public Janela11() {
        setLayout(null);
        label1=new JLabel("Aceite o Rock n Roll...");
        label1.setBounds(10,10,400,30);
        add(label1);
        check1=new JCheckBox("Aceitar");
        check1.setBounds(10,50,100,30);
        check1.addChangeListener(this);
        add(check1);
        botao1=new JButton("Continuar");
        botao1.setBounds(10,100,100,30);
        add(botao1);
        botao1.addActionListener(this);
        botao1.setEnabled(false);
    }
    
    public void stateChanged(ChangeEvent e) {
        if (check1.isSelected()==true) {
        	botao1.setEnabled(true);
        } else {
        	botao1.setEnabled(false);	
        }
    }

    public void actionPerformed(ActionEvent e) {
        if (e.getSource()==botao1) {
            System.exit(0);
        }
    }
    
    public static void main(String[] ar) {
    	Janela11 formulario1=new Janela11();
        formulario1.setBounds(0,0,350,200);
        formulario1.setVisible(true);
    }        
}
```