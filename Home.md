# Welcome to the POO wiki!

## Janela 1

```java
package Janelas;

import java.awt.Color;
import java.awt.Cursor;
import java.awt.Toolkit;

import javax.swing.JFrame;

public class Janela1 extends JFrame{

	public Janela1(){
		
		JFrame Janela1 = new JFrame();
		
		//Definicao do tamanho da janela
		Janela1.setBounds(200,200,200,200);
		//Definicao metodo fechar janela
		Janela1.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		//Alterar cursor
		Janela1.setCursor(Cursor.getPredefinedCursor(Cursor.CROSSHAIR_CURSOR));
		//Alterar cor de fundo
		Janela1.getContentPane().setBackground(Color.BLUE);
		//Dar visibilidade a janela
		Janela1.setVisible(true);
	}
	
	
}
```
## Janela 2

```java
package Janelas;

import javax.swing.BorderFactory;
import javax.swing.JFrame;
import javax.swing.JPanel;


public class Janela2 extends JFrame{
	
	public Janela2(){
		
		setSize(300,200);
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		setTitle("Exemplo de JPanel");
		
		//Criação do novo JPanel
		JPanel painel = new JPanel();
		//Borda com titulo e aplicar ao JPanel
		painel.setBorder(BorderFactory.createTitledBorder(" Painel "));
		//Inserir JPanel na JFrame
		getContentPane().add(painel);
		setVisible(true);
		
		
	}

}
```
## Janela 3
 
```java
package Janelas;

import java.awt.Color;
import java.awt.Font;
import java.util.Date;

import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JPanel;

public class Janela3 extends JFrame{
	
	public Janela3(){
		setTitle("Exemplo de utilização de JLabel");
		setSize(200,100);
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		JPanel painel = new JPanel();
		
		Date data = new Date(System.currentTimeMillis());
		
		//Criando JLabels
		JLabel label1 = new JLabel("Welcome Home!!!");
		JLabel label2 = new JLabel("Aula de POO");
		JLabel label3 = new JLabel("Data: "+data.toString());
		
		//Definindo a Fonte da Label
		label2.setFont(new Font("Arial",Font.ITALIC,24));
		label1.setForeground(Color.BLUE);
		label3.setToolTipText("Label do Horário Mostrado");
		
		painel.add(label1);
		painel.add(label2);
		painel.add(label3);
		
		add(painel);
		
		setVisible(true);
		
		
	}

}
```

Na pasta do projeto, colar a figura que usará na aplicação.

```java
package Janela;

import javax.swing.*;
import java.awt.*;

public class Janela extends JFrame{

	JLabel imagem;
	public Janela(){
		super("Uso da classe JLabel do Swing com Imagem");
		Container tela = getContentPane();
		ImageIcon icone = new ImageIcon("Duke.jpg");
		imagem = new JLabel(icone);
		tela.add(imagem);
		setSize(500, 460);
		setVisible(true);
	}

	public static void main(String args[]){
		Janela app = new Janela();
		app.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
	}
}
```
## Janela com botões
```java
package Janelas;

import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

import javax.swing.JPanel;
import javax.swing.JFrame;
import javax.swing.JButton;
import javax.swing.JOptionPane;

public class Janela4 extends JFrame implements ActionListener{
	
	public Janela4(){
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		setSize(400,450);
		JPanel painel = new JPanel();
		JButton btnOK = new JButton("OK");
		JButton btnSAIR = new JButton("SAIR");
		
		btnSAIR.addActionListener(new ActionListener() {
			
			@Override
			public void actionPerformed(ActionEvent e) {
				// TODO Auto-generated method stub
				JOptionPane.showMessageDialog(null, "Você clicou no botão SAIR");
				System.exit(0);
			}	
		});
		
		btnOK.setName("btnOK");
		
		btnOK.addActionListener(this);
		painel.add(btnOK);
		painel.add(btnSAIR);
		
		add(painel);
		setVisible(true);
	}

	public void actionPerformed(ActionEvent arg0){
		JButton botao = (JButton)arg0.getSource();
		JOptionPane.showMessageDialog(null, "Você clicou em um botão");
	}
			
	}
```