Para instalar e executar, siga os seguintes passos:  

1. Clone o repositório  
        ```
        $ git clone https://github.com/lctheodoro/LibraryFree.git
        ```
2. Entre no repositório  
        ```
        $ cd LibraryFree
        ```
3. Instale o virtualenv  
        ```
        $ pip install virtualenv
        ```
4. Crie um novo virtualenv  
        ```
        $ virtualenv -p python3 flask
        ```
5. Execute o virtualenv  
        ```
        $ . flask/bin/activate
        ```
6. Caso já não tenha, instale o PostgreSQL e o pacote python3-dev  
        ```
        $ sudo apt install postgresql postgresql-contrib python3-dev
        ```
7. Crie o banco de dados *libraryfree* no seu PostgreSQL local   
        ```
        $ sudo -u postgres createdb libraryfree
        ```
8. Instale as dependências  
        ```
        $ flask/bin/pip3 install -r requirements.txt
        ```
9. Aplique as variáveis de ambiente  
        ```
        $ export APP_SETTINGS=config.DevelopmentConfig  
        ```    
        ```
        $ export LIBRARYFREE_DB_URI="postgres:///libraryfree"  
        ```
10. Realizar as *migrations* do banco de dados  
        ```
        $ python3 run.py db init
        ```  
        ```
        $ python3 run.py db migrate
        ```  
        ```
        $ python3 run.py db upgrade  
        ```  
        ```
        $ python3 run.py admin emaildoadmin@obrigatorio.com
        ```  

11. Execute o programa   
        ```
        $ python3 run.py runserver
        ```  
12. Execute o servidor de notificações em outro terminal  
        ```
        $ python3 run.py notify
        ```  
13. Para parar a execução, basta pressionar CTRL+C  
14. Para sair do *virtualenv*  
        ```
        $ deactivate
        ```

Certifique-se de sempre realizar o passo 9 novamente em execuções futuras.