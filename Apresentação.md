## Apresentação
Petmática é um software escrito em Javafx. Foi pensado para o ambiente desktop multiplataforma, ou seja, poderá ser utilizado no Windows, Linux ou MacOs. Seu foco é apresentar exercícios matemáticos compatíveis com a ementa das séries iniciais. Para utilizá-lo o usuário deve primeiramente escolher um avatar pet, dentre os disponíveis. Finalmente, uma questão surge na tela com campos de múltipla escolha, onde o usuário do sistema poderá selecionar apenas uma correta através do clique em um botão de rádio. O espaço disponível na tela é dividido entre a questão corrente, um gerador de tabuada e o espaço reservado para a depuração da questão, em caso de erro. O usuário terá apenas uma chance de inserir sua resposta para o problema. Independente de acertar o não, o usuário sempre receberá feedback da questão, bem como sua recompensa através de pontuação ou dicas e curiosidades.

## Tela de Início
![Tela de Início](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/b7364eb1-0a96-4d49-abd9-6e56df3047e0/pet_home_.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211215T004444Z&X-Amz-Expires=86400&X-Amz-Signature=0e8f8632f7e682e27d52ce713cab7a8ca4a4c42df66b47a47a2033e9195a80c4&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22pet_home%2520.png%22&x-id=GetObject)

## Tecnologias
O desenvolvimento das telas foi feito com o auxílio da ferramenta Scene Builder, um dos mais proeminentes editores WYSIWYG para FXML. A linguagem de marcação FXML é capaz de armazenar todas as informações necessárias para a geração de controles como botões, campos de textos, labels entre outros (EBBERS, 2014). Por isso, Scene Builder e FXML formam uma união perfeita, pois facilitam a criação de interfaces complexas e separam a lógica do sistema e o boilerplate necessário para gerar a parte visual. Tudo isso é organizado conforme os padrões de arquitetura Model View Controller (MVC).

![Tecnologias](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/d07e29b0-da86-4a70-b484-ec7af37c2f23/pet_fxml___.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211215T004639Z&X-Amz-Expires=86400&X-Amz-Signature=0cceb19619c70d1283556c212da157d28766ddcf5c75a8253a25015424bdaf53&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22pet_fxml__%2520.png%22&x-id=GetObject)

## Componentização
Durante a _layoutização_ de Petmática foi largamente utilizada a técnica de componentização. Isso permitiu o reaproveitamento de código FXML e, por consequência, maior performance e organização do boilerplate.

![Componentização](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/34109395-1361-4a34-b475-2bb5949de2ec/pet_addition__.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211215T004708Z&X-Amz-Expires=86400&X-Amz-Signature=92cf7a60cf51bcb9d6622e94fd2109a87e7a1de9ff96aeeedc42cc0026cb456a&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22pet_addition__.png%22&x-id=GetObject)



