# Libft

![Automatic evaluation: 125 %, all functions correct, bonus 9 out of 9](https://github.com/Alibababs/libft/assets/155173056/88e33dee-b1c2-4871-b458-5de6bcf8dc31)

My first C library: 43 functions that rewrite part of the standard library and add tools for strings and linked lists. I used it in my later projects in C, such as [minishell](https://github.com/Alibababs/minishell) and [cub3D](https://github.com/Alibababs/cub3d).

## Functions

| Group | Functions |
| --- | --- |
| Characters | `ft_isalpha` `ft_isdigit` `ft_isalnum` `ft_isascii` `ft_isprint` `ft_toupper` `ft_tolower` |
| Strings | `ft_strlen` `ft_strlcpy` `ft_strlcat` `ft_strchr` `ft_strrchr` `ft_strncmp` `ft_strnstr` `ft_strdup` |
| Memory | `ft_memset` `ft_bzero` `ft_memcpy` `ft_memmove` `ft_memchr` `ft_memcmp` `ft_calloc` |
| Conversion | `ft_atoi` `ft_itoa` |
| New strings | `ft_substr` `ft_strjoin` `ft_strtrim` `ft_split` `ft_strmapi` `ft_striteri` |
| Output | `ft_putchar_fd` `ft_putstr_fd` `ft_putendl_fd` `ft_putnbr_fd` |
| Linked lists (bonus) | `ft_lstnew` `ft_lstadd_front` `ft_lstadd_back` `ft_lstsize` `ft_lstlast` `ft_lstdelone` `ft_lstclear` `ft_lstiter` `ft_lstmap` |

## Build and use

You need `make` and a C compiler.

```bash
git clone https://github.com/Alibababs/libft.git
cd libft
make          # builds libft.a
make bonus    # adds the linked list functions
```

Example, saved as `main.c` in the same folder:

```c
#include "libft.h"

int	main(void)
{
	char	**words;
	int		i;

	words = ft_split("hello 42 paris", ' ');
	if (!words)
		return (1);
	i = 0;
	while (words[i])
	{
		ft_putendl_fd(words[i], 1);
		free(words[i]);
		i++;
	}
	free(words);
	return (0);
}
```

```bash
cc main.c libft.a -o example
./example
```
