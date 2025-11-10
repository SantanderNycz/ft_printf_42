# ft_printf_42

## Descrição  
Este projecto implementa a função `ft_printf`, inspirada na função padrão `printf` da biblioteca C, adaptada aos requisitos da escola **42 Porto**.  
O objetivo é reforçar conhecimentos em C, manipulação de variáveis variádicas (`va_list`), formatação de strings, e boas práticas de programação de baixo nível.

## Funcionalidades suportadas  
- Impressão de strings (`%s`)  
- Impressão de caracteres (`%c`)  
- Impressão de inteiros decimais com sinal (`%d`, `%i`)  
- Impressão de inteiros sem sinal (`%u`)  
- Impressão em hexadecimal (`%x`, `%X`)  
- Impressão de ponteiros (`%p`)  
- Impressão do símbolo literal (`%%`)  
- Conversões auxiliares: itoa, utoa, base hexadecimal, etc.

## Estrutura do projeto  

```bash
├── Makefile
├── ft_printf.h
├── ft_printf.c
├── ft_printf_utils.c
├── ft_puthex.c
├── ft_print_pointer.c
├── ft_itoa.c
├── ft_utoa.c
├── ft_strchr.c
└── ft_atoi.c
```

- **Makefile**: contém as regras de compilação e limpeza.  
- **.c / .h**: os módulos específicos para cada funcionalidade.

## Compilação e instalação  

```bash
make
```

Isso irá gerar a biblioteca ou o programa executável (dependendo da configuração).
Para limpar arquivos object ou executáveis gerados:

```bash
make clean
make fclean
```

Para recompilar do zero:

```bash
make re
```

## Utilização

Inclui o header ft_printf.h no teu arquivo C e invoca:

```bash
#include "ft_printf.h"

int main(void) {
    ft_printf("Hello %s!\n", "world");
    ft_printf("Pointer: %p\n", (void*)main);
    ft_printf("Hex: %x, Upper: %X\n", 255, 255);
    return 0;
}
```

## Limitações conhecidas

- Não suporta flags de largura ou precisão ou modificadores de comprimento (como hh, ll, z, etc).

- Formatação de floats (%f) não implementada.

- Algumas combinações de flags avançadas podem não funcionar da forma esperada.

## Testes

- São altamente recomendados testes comparativos entre a ft_printf e a versão padrão printf.
Exemplo:

./your_program > out_ft.txt
./your_program_using_printf > out_std.txt
diff out_ft.txt out_std.txt

## Contribuições

Este projecto é parte dos exercícios da 42 Porto. Se quiseres contribuir, estás à vontade para abrir issues ou pull requests. Por favor, assegura que o código esteja comentado adequadamente e siga o estilo de codificação definido pela escola.

## Autor

Leonardo Santander Nycz (GitHub: SantanderNycz)
Projecto desenvolvido durante a formação na 42 Porto.
