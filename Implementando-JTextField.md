```java
package Janela;

import static javax.swing.JOptionPane.showMessageDialog;

import java.awt.GridLayout;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.io.IOException;

import javax.swing.JButton;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JOptionPane;
import javax.swing.JPanel;
import javax.swing.JTextField;
public class Janela9 extends JFrame implements ActionListener{
	
    JTextField txtNome;
    JButton btnOk;
    JButton btnSair;
    JLabel label;
    
    public Janela9(){
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setSize(450,60);
        setTitle("JTextField");
        JPanel painel = new JPanel();
        label = new JLabel("Digite seu nome:");
        txtNome = new JTextField();
        painel.setLayout(new GridLayout(1,3));
        btnOk = new JButton("OK");
        btnOk.setName("btnok");
        btnOk.addActionListener(this);
        btnSair = new JButton("Sair");
        btnSair.setName("btnSair");
        btnSair.addActionListener(this);
        painel.add(label);
        painel.add(txtNome);
        painel.add(btnOk);
        painel.add(btnSair);
        add(painel);
        setVisible(true);
	
	
}

    public void actionPerformed(ActionEvent arg0) {
        JButton botao = (JButton)arg0.getSource();
        if (botao.getName().equals("btnok")){ 
            JOptionPane.showMessageDialog(null,"Seu nome é: " +    	txtNome.getText());
            txtNome.setText("");
        }else if (botao.getName().equals("btnSair")){
        	showMessageDialog(null, "Botão Sair");
	           System.exit(0);
	        }
        }
    }
```