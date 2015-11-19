Classe 1 - Janela8 Modelo com duas Classes

```java
package Janela;

import java.awt.FlowLayout;
import javax.swing.JButton;
import javax.swing.JFrame;
import javax.swing.JPanel;

public class Janela8 extends JFrame{
    private JButton btnPrimeiro, btnSegundo, btnTerceiro,btnSair;
    private JPanel jpnBotoes;
    private ActionJan8 listener;

    public Janela8() {
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setSize(300,100);
        listener = new ActionJan8(this);
        criaBotoes();
        setVisible(true);
    }
    private void criaBotoes(){
        jpnBotoes = new JPanel(new FlowLayout());
        btnPrimeiro = new JButton("Primeiro");
        btnPrimeiro.setName("btnPrimeiro");
        btnSegundo = new JButton("Segundo");
        btnSegundo.setName("btnSegundo");
        btnTerceiro = new JButton("Terceiro");
        btnTerceiro.setName("btnTerceiro");
        btnSair = new JButton("Sair");
        btnSair.setName("btnSair");
        
        jpnBotoes.add(btnPrimeiro);
        jpnBotoes.add(btnSegundo);
        jpnBotoes.add(btnTerceiro);
        jpnBotoes.add(btnSair);
        btnPrimeiro.addActionListener(listener);
        btnSegundo.addActionListener(listener);
        btnTerceiro.addActionListener(listener);
        btnSair.addActionListener(listener);
        add(jpnBotoes);
    }
}
```
Classe 2 - Janela8Action
```java
package Janela;

	import static javax.swing.JOptionPane.showMessageDialog;
	import java.awt.event.ActionEvent;
	import java.awt.event.ActionListener;
	import javax.swing.JButton;
	import javax.swing.JFrame;

	public class ActionJan8 implements ActionListener{

	    private JFrame janela; 

	    public ActionJan8(JFrame janela) {
	        this.janela = janela;
	    }
	    public void actionPerformed(ActionEvent arg0) {
	        JButton botao = (JButton) arg0.getSource();
	        if(botao.getName().equals("btnPrimeiro")){
	            showMessageDialog(null, "Botão Primeiro");
	            janela.setTitle("Botão Primeiro");
	        }
	        if(botao.getName().equals("btnSegundo")){
	            showMessageDialog(null, "Botão Segundo");
	            janela.setTitle("Botão Segundo");
	        }
	        if(botao.getName().equals("btnTerceiro")){
	            showMessageDialog(null, "Botão Terceiro");
	            janela.setTitle("Botão Terceiro");
	        }
	        if(botao.getName().equals("btnSair")){
	            showMessageDialog(null, "Botão Sair");
	           System.exit(0);
	        }
	        
	    }
	}
```