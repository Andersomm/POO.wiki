Janela 5 - ActionListener

```java
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JFrame;
import javax.swing.JPanel;
import javax.swing.JOptionPane;


public class Janela5 extends JFrame implements ActionListener{
	
	public Janela5(){
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		setSize(400, 450);
		JPanel painel = new JPanel();
		
		JButton btnOk = new JButton("OK");
		JButton btnSair = new JButton("Sair");
		
		btnOk.setToolTipText("OK");
		btnSair.setToolTipText("Sair");
		
		
		btnSair.addActionListener(new ActionListener(){
			public void actionPerformed(ActionEvent arg0) {
				JOptionPane.showMessageDialog(null,"Você clicou no botão Sair");
				System.exit(0);
			}
		});
		
		btnOk.addActionListener(new ActionListener(){
			public void actionPerformed(ActionEvent arg0) {
				JOptionPane.showMessageDialog(null,"Você clicou no botão OK");
				
			}
		});
		
		
		ImageIcon icon = new ImageIcon("homer.jpg");
		
		JButton btnImagem = new JButton(icon);
		
		btnImagem.setName("btnImagem");
		btnImagem.setToolTipText("Viva a Cerveja...");
		
		painel.add(btnOk);
		painel.add(btnSair);
		painel.add(btnImagem);
		add(painel);
		setVisible(true);
			
	}

	@Override
	public void actionPerformed(ActionEvent e) {
		// TODO Auto-generated method stub
		JOptionPane.showMessageDialog(null, "Você clicou no botão Sair.");
		System.exit(0);
	}
}
```