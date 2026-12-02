# CS-COURSE: anotações e exemplos de C#

Caderno de estudo de **C#** em forma de código comentado. Os arquivos acompanham a progressão de um curso introdutório e usam um **sistema bancário** (`SistemaBancario`) como exemplo recorrente: um `Gerente` com nome, idade e CPF, que pode aprovar as horas de um funcionário.

Os comentários em português dentro de cada arquivo são parte do conteúdo: eles explicam o conceito junto ao código.

> **Importante:** são trechos ilustrativos, não uma solução compilável. Vários arquivos têm o seu próprio `Main` e um deles contém um erro **proposital** para demonstrar o aviso do compilador. Veja [Como testar um exemplo](#como-testar-um-exemplo).

---

## Mapa dos arquivos

| Tema | Arquivo | O que mostra |
|---|---|---|
| **Variáveis** | [`VariaveisEX1.cs`](VariaveisEX1.cs) | O que é uma variável, a palavra `var` e a inferência de tipo |
| | [`VariaveisEX2.cs`](VariaveisEX2.cs) | Os tipos básicos (`int`, `string`, `decimal`, `bool`) e a forma `<tipo> <nome> = <valor>;` |
| **Classes** | [`GerenteEX1.cs`](GerenteEX1.cs) | A classe `Gerente` e suas propriedades (`Nome`, `Idade`, `Cpf`) |
| | [`GerenteEX2.cs`](GerenteEX2.cs) | Acrescenta o método `AprovarHorasDeFuncionarios(int cpf)` |
| **Objetos** | [`InstanciaObjetoEX1.cs`](InstanciaObjetoEX1.cs) | Instanciar uma classe com `new` e guardar o objeto em uma variável |
| **Namespaces** | [`NamespacesEX1.cs`](NamespacesEX1.cs) | Duas classes com o mesmo nome no mesmo namespace: o erro do compilador |
| | [`NamespacesEX2.cs`](NamespacesEX2.cs) | A correção: nomes diferentes (`ClasseUm`, `ClasseDois`) |
| | [`AcessandoNameSpacesEX1.cs`](AcessandoNameSpacesEX1.cs) | Acessar um membro de outro namespace com o operador ponto |
| | [`AcessandoNameSpacesEX2.cs`](AcessandoNameSpacesEX2.cs) | A forma mais prática, com a diretiva `using` |
| **Texto** | [`FucoesTextoEX1.cs`](FucoesTextoEX1.cs) | Reservado para funções de texto. Ainda está vazio |

## Os conceitos em detalhe

### Variáveis e tipos

```csharp
int cpf = 123456789;
string nome = "Vinícius França";
decimal salario = 15000;
bool funcionarioAtivo = true;
```

Uma variável é um nome dado a um espaço de memória. Em C# cada uma tem um tipo, que define o tamanho e o que ela pode guardar. Os tipos básicos se dividem em integrais (`int`, `long`, `char`...), ponto flutuante (`float`, `double`), `decimal` (usado para valores monetários, por não ter erros de arredondamento binário), booleanos e tipos que aceitam nulo.

### Classes, propriedades e métodos

```csharp
public class Gerente {
    public string Nome { get; set; }
    public int Idade { get; set; }
    public int Cpf { get; set; }

    public void AprovarHorasDeFuncionarios(int cpf) {
        // Lógica para aprovar horas
    }
}
```

A classe é uma **abstração do mundo real**: modela quem são os atores do sistema (propriedades) e o que eles fazem (métodos). Escolher o que modelar é a **modelagem de domínio**, que em um projeto real se faz junto com quem conhece o negócio.

### Instanciação

```csharp
var objetoGerente = new Gerente();
```

A classe é só a descrição. O `new` cria o **objeto** na memória, pronto para ser usado. `var` deixa o compilador deduzir o tipo (`Gerente`).

### Namespaces

O namespace **organiza** o código e evita conflito de nomes, como as pastas de um sistema operacional: dois arquivos com o mesmo nome não podem conviver na mesma pasta, e duas classes com o mesmo nome não podem conviver no mesmo namespace.

```csharp
// Qualificando o nome completo
ProgramaPrincipal.ClasseDois obj = new ProgramaPrincipal.ClasseDois();

// Ou importando com using
using ProgramaPrincipal;
ClasseDois obj = new ClasseDois();
```

As duas formas funcionam. No dia a dia, o `using` no topo do arquivo é o mais comum.

## Como testar um exemplo

Como os arquivos são recortes, o caminho mais simples é montar um projeto de console com os arquivos que se completam. Por exemplo, para testar a instanciação:

```bash
dotnet new console -n Teste --use-program-main
cd Teste
rm Program.cs
cp ../GerenteEX2.cs ../InstanciaObjetoEX1.cs .
dotnet run
```

`GerenteEX2.cs` define a classe e `InstanciaObjetoEX1.cs` traz o `Main` que a instancia. O programa não imprime nada: o objetivo do exemplo é só a criação do objeto.

Para ver o erro de nome duplicado, copie sozinho o `NamespacesEX1.cs`: o compilador recusa a segunda `ClasseUm`, e é exatamente isso que o arquivo quer mostrar.

## O que vem a seguir

Preencher `FucoesTextoEX1.cs` (manipulação de texto) e seguir os assuntos naturais do curso: estruturas de decisão e repetição, coleções, herança e interfaces. Esse caminho em orientação a objetos aparece em Java nos repositórios [Inheritance](https://github.com/VFSVINI/Inheritance) e [OnePiece](https://github.com/VFSVINI/OnePiece).
