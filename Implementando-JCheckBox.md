```java
package Janela;

import javax.swing.*;
import javax.swing.event.*;
public class Janela10 extends JFrame implements ChangeListener{
   
	private JCheckBox check1,check2,check3;
    
	public Janela10() {
        setLayout(null);
        check1=new JCheckBox("Hamilton");
        check1.setBounds(10,10,150,30);
        check1.addChangeListener(this);
        add(check1);
        check2=new JCheckBox("Massa");
        check2.setBounds(10,50,150,30);
        check2.addChangeListener(this);        
        add(check2);
        check3=new JCheckBox("Nasser");
        check3.setBounds(10,90,150,30);
        check3.addChangeListener(this);        
        add(check3);        
    }
    
    public void stateChanged(ChangeEvent e){
        String cad="";
        if (check1.isSelected()==true) {
            cad=cad+"Hamilton-";
        }
        if (check2.isSelected()==true) {
            cad=cad+"Massa-";
        }
        if (check3.isSelected()==true) {
            cad=cad+"Nasser-";
        }
        setTitle(cad);
    }

    public static void main(String[] ar) {
        Janela10 formulario1=new Janela10();
        formulario1.setBounds(0,0,300,200);
        formulario1.setVisible(true);
    }    
}
```