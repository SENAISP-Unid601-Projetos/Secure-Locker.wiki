Utilizaremos o diagrama de caso, para modelar nosso projeto Secure Lockers. Nosso projeto inicialmente terá dois atores, os quais são:
* Ator Administrador;
* Ator Aluno;

E com base nesses atores terão casos, onde cada caso possa pertencer unicamente a um ator ou aos dois. Os casos que encontramos em nosso projeto onde ou o Ator Administrador ou Ator Aluno terão são:

* **Cadastro Aluno** onde somente o Ator Administrador terá acesso; 

**Explicação:** Nesse caso apenas o Administrador pode cadastrar o aluno, somente o Administrador terá acesso ao Software e a tela de cadastro.

* * **Cadastro curso** onde somente o Ator Administrador terá acesso;

**Explicação:** Nesse caso apenas o Administrador pode cadastrar um curso novo que possa abrir na instituição SENAI, mas somente o Administrador pode adicionar um novo curso.

* **Consultar Relatório** onde somente o Administrador poderá visualizar o relatório;

**Explicação:** Nesse caso apenas o Administrador poderá visualizar os dados contidos no dentro do relatório como Nome, Matricula, Número Do Cartão RFID, Horário de acesso, Curso e etc.

* ****Acesso ao cartão**** onde Ator Aluno e Ator Administrador terão acesso ao cartão;

**Explicação:** Será disponibilizado um cartão RFID para os alunos que forem associados A AAPM para seus armários específicos, mas o Administrador terá um cartão que será uma chave mestra que poderá abrir o armário para casos onde o aluno esqueça o cartão dele ou precise liberar o acesso ao armário e etc.

* **Acesso aos dados** onde somente o Administrador terá acesso para visualizar;

**Explicação:** O Administrador terá acesso aos dados obtidos pela matricula do aluno e também dos horários de acesso aos armários de cada aluno.

* **Acesso aos armários** onde tanto Ator Aluno terá acesso ao armário como também o Ator Administrador;

**Explicação:** Os dois terão acesso por conta dos carões que serão disponibilizados a ambos.

* **Consultar disponibilidade** de armário que apenas o Ator Administrador terá como fazer essa visualização;

**Explicação:** Apenas o Administrador terá como visualizar os armários que estarão disponíveis ou ocupados, assim como sua numeração e as informações do aluno que o ocupa.




<img width="900" alt="diagrama de caso" src="https://github.com/SSancaSH-Projetos/Secure-Locker/assets/135359228/2fd2d290-05e1-41cd-ab58-6e699fe2f47d">


 
 
