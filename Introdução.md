# INTRODUÇÃO

- [Âmbito](https://github.com/DevComputaria/GuiaSegurancaParaDevs/wiki/%C3%82mbito)
- [Público]()
- [Como este padrão de codificação é organizado]()
- [História]()
- [Regras de codificação seguras ISO/IEC 17961 C]()
- [Seleção e Validação de Ferramentas]()
- [Análise de manchas]()
- [Regras versus Recomendações]()
- [Teste de conformidade]()
- [Processo de Desenvolvimento]()
- [Uso]()
- [Qualidades do sistema]()
- [Código gerado automaticamente]()
- [Regulamentos governamentais]()
- [Confirmações]()

Esta norma fornece regras para codificação segura na linguagem de programação C. O objetivo dessas regras e recomendações é desenvolver sistemas seguros, confiáveis e seguros, por exemplo, eliminando comportamentos indefinidos que podem levar a comportamentos de programas indefinidos e vulnerabilidades exploráveis. A conformidade com as regras de codificação definidas nesta norma é necessária (mas não suficiente) para garantir a segurança, confiabilidade e segurança dos sistemas de software desenvolvidos na linguagem de programação C. Também é necessário, por exemplo, ter um design seguro e seguro. Sistemas críticos à segurança normalmente têm requisitos mais rigorosos do que são impostos por este padrão de codificação, por exemplo, exigindo que toda a memória seja estaticamente alocada. No entanto, a aplicação deste padrão de codificação resultará em sistemas de alta qualidade que são confiáveis, robustos e resistentes ao ataque.

Cada regra consiste em um título,uma descriçãoe exemplos de código não compatíveis e soluções compatíveis,bem como outras informações descritas em Como este padrão de codificação é organizado. O título é uma descrição concisa, mas às vezes imprecisa da regra. A descrição especifica os requisitos normativos da regra. Os exemplos de código não conformes são exemplos de código que constituiriam uma violação da regra. As soluções compatíveis que acompanham demonstram um código equivalente que não viola a regra ou quaisquer outras regras neste padrão de codificação.

Um padrão de codificação bem documentado e executável é um elemento essencial de codificação na linguagem de programação C. As normas de codificação incentivam os programadores a seguir um conjunto uniforme de regras determinadas pelos requisitos do projeto e organização, e não pelas preferências individuais dos programadores. Uma vez estabelecidos, esses padrões podem ser usados como uma métrica para avaliar o código fonte (usando processos manuais ou automatizados).

Os padrões de codificação do CERT estão sendo amplamente adotados pela indústria. A Cisco Systems, Inc. anunciou sua adoção do CERT C Secure Coding Standard como um padrão de programação de linha de base em seu desenvolvimento de produtos em outubro de 2011 na conferência anual secCon da Cisco. Recentemente, a Oracle integrou todos os padrões de codificação seguros do CERT em seus padrões de codificação seguras existentes. Esta adoção é o passo mais recente de uma longa colaboração: CERT e Oracle trabalharam anteriormente juntos na autoria do Padrão de Codificação Segura oracle cert para Java (Addison-Wesley, 2011).

Esta wiki contém atualizações contínuas do padrão entre os lançamentos oficiais publicados. Se você estiver interessado em contribuir com as regras, crie uma conta na wiki e, em seguida, solicite privilégios de contribuinte enviando uma solicitação para info@sei.cmu.edu.

O eNewsletter Secure Coding contém novidades da CERT Secure Coding Initiative, bem como resumos de atualizações recentes para as regras padrão. Se você estiver interessado em receber atualizações diretamente, assine o eNewsletter através do nosso site ou envie uma solicitação para info@sei.cmu.edu . 


