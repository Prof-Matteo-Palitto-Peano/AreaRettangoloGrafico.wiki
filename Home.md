
Utilizzando l’IDE Netbeans implementare una Finestra della Classe NewJFrame contenente:
due Bottoni (Classe Button), tre caselle di testo (Classe TextField)  e tre etichette (Label) come mostrato in figura:

![image](https://user-images.githubusercontent.com/56297329/67616393-5b673d80-f7d8-11e9-9ac4-eacab9b26230.png)
Il programma dovrà leggere la base e l’altezza di un rettangolo e calcolarne l’area.

***
Direttiva:
Annullare i valori di defoult delle caselle di testo durante il run time, ossia settare a > null la proprietà text inserendo le opportune istruzioni **jTextField.setText(null)** nel costruttore della **Classe NewJFrame**.
Suggerimento

` public NewJFrame() {`

        `initComponents();`

        `jTextField1.setText(null);`

        `jTextField2.setText(null);`

        `jTextField3.setText(null);`

    `}`

***

## Direttiva:
Settare in fase di costruzione la proprietà text dei pulsanti (scrivendo Calcola e Cancella) e delle etichette (scrivendo base, altezza e area).
Suggerimento:
agire nella sezione “palette” dell’IDE


***

## Direttiva:
Settare a 100pt la dimensione orizzontale (proprietà Horizontal Size) delle tre caselle di testo.
Suggerimento:
agire nella sezione “palette” dell’IDE

***

## Ulteriori suggerimenti:
` private void jButton1ActionPerformed(java.awt.event.ActionEvent evt) {                                         `
        `//dichiarazione delle tre variabili double`
        `double base, altezza, area; `
        `//lettura dalla casella di testo che contiene la misura della base`
        `base = Double.parseDouble(jTextField1.getText());`
         `//lettura dalla casella di testo che contiene la misura dell'altezza`
        `altezza = Double.parseDouble(jTextField2.getText()); `
        `//calcolo della misura della base`
        `area = base*altezza; `
        `//assegnazione risultato alla casella di testo dell'area`
        `jTextField3.setText(Double.toString(area));`
    `}     `

***

Suggerimento

  `private void jButton2ActionPerformed(java.awt.event.ActionEvent evt) {                                         
        //cancella il testo delle tre caselle di testo
        jTextField1.setText("");
        jTextField2.setText("");
        jTextField3.setText("");
        
    } `  

***

Direttiva
Fare in modo che la finestra implementata si avvii con il pulsante Run Project.
Suggerimento:

`public class areaRettangolo {
    public static void main(String[] args) {
        // avviabilità tramite pulsante "Run Project"
        new NewJFrame().setVisible(true);
    }
   
}`