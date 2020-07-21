                              	Reverse a string using pointers.
#include <stdio.h> 
#include <string.h>
void reverse(char* str) 
{ 
	int l, i; 
	char *begin, *end, ch; 
	l = strlen(str); 
	begin = str; 
	end = str; 
	for (i = 0; i < l - 1; i++) 
		end++;  
	for (i = 0; i < l / 2; i++)
	{ 

		ch = *end; 
		*end = *begin; 
		*begin = ch; 
		begin++; 
		end--; 
	}
} 
int main() 
{ 
	char str[100]; 
	printf("Enter a string: ");
	scanf("%s",&str); 
	reverse(str);  
	printf("Reverse of the string: %s\n", str); 
    return (0); 
} 
