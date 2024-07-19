# **************************************************************************** #
#                                                                              #
#                                                         :::      ::::::::    #
#    Makefile                                           :+:      :+:    :+:    #
#                                                     +:+ +:+         +:+      #
#    By: myousaf <myousaf@student.42.fr>            +#+  +:+       +#+         #
#                                                 +#+#+#+#+#+   +#+            #
#    Created: 2024/04/08 15:41:48 by myousaf           #+#    #+#              #
#    Updated: 2024/05/06 10:55:01 by myousaf          ###   ########.fr        #
#                                                                              #
# **************************************************************************** #

NAME	=	libft.a
CC		=	cc
CFLAGS	=	-Wall -Wextra -Werror
LDFLAGS	=	-g3 -O2 -fsanitize=address
CFILES	=	$(shell find . -name '*.c')
OFILES	=	$(CFILES:.c=.o)
RM		=	rm -f
FR		=	$(shell find . \( -name "*.a" -o -name "*.o" \)) \
			$(shell find . \( -name ".vscode" -o -name "*.dSYM" -o -name "*.out" \))

all:$(NAME)

$(NAME) : $(OFILES)
	@ar -rcs $(NAME) $(OFILES)

%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@

clean:
	@$(RM) $(OFILES)

fclean:clean
	@$(RM) $(FR)

re: fclean all
	@$(RM) $(FR)

$(NAME): $(CFILES)

$(OFILES): $(CFILES)

$(RM): $(OFILES)

.PHONY: all clean fclean re
