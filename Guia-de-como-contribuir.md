# Bem vindo a wiki do Projeto.

Por enquanto só temos aqui um guia de como trabalhar no repositório.

**Inicialmente, até todos se acostumarem, vamos adotar um modo de trabalho simplificado.**

# Parte 1:

Para trabalhar no desenvolvimento:

1. Faça um fork do repositório na sua própria conta do github, e clone a com a url do SEU FORK.

```
git clone <url do projeto>
```

2. Para incluir suas mudanças, envie as mudanças para o seu repositório:
```
git push origin master
```

3. Para incluir no repositório comum, faça um pull request. 
Basta clicar no botãozinho "New Pull Request" dentro do seu repositório que ele mandará as mudanças do seu repositório para aprovação.



# Parte 2:

Para cadastrar o rastrear repositório do professor na sua copia local:
```
git remote add upstream https://github.com/wuerges/iccad2016uffs.git
```

Para buscar as mudanças de todos os repositórios remotos cadastrados:
```
git pull upstream master
```

