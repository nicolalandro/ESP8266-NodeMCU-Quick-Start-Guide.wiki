# Installare i Driver
Potrebbe non essere necessario installare il driver, il vostro pc potrebbe riconosce la Board automaticamente.
Se ciò non accade, è necessario installare i driver. Se avete un NodeMCU v0.9 o un chip per il seriale-USB chx i driver sono scaricabili in versione aggiornata su [questo sito](http://www.wch.cn/download/CH341SER_LINUX_ZIP.html) (per windows è il file .zip senza esplicitamente scritto windows).
Per installare i driver su linux è necessario 
*compilare, quindi dopo essersi posizionati col terminale nella cartella contenente il driver eseguire il comando:
`sudo make`
*caricarlo:
`sudo make load`
*se si se si desidera eliminarlo
`sudo make unload`
# Programming Mode

