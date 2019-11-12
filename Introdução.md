Este pacote permite gerenciar cobranças de transações.

Instalação# 

Primeiro passo## 
Comece instalando a biblioteca utilizando o comando
`composer require octo/payment`

Segundo passo## 
Adicione o ServiceProvider ao providers array no arquivo `config/app.php`
`Octo\Payment\ServiceProvider::class,`