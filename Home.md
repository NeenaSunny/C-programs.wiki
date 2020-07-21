                                    Sort a given list of strings
#include<stdio.h>
#include<conio.h>
#include<string.h>
int main()
{
	int i,j,s,p;
	char a[50][50],b[50];
	printf("Enter the number of strings in the list :");
	scanf("%d",&s);
	printf("Enter the elements :\n");
	for(i=0;i<s;i++)
	{
		scanf("%s",&a[i]);
	}
	for(i=0;i<s;i++)
	{
		for(j=i+1;j<s;j++)
		{
			if(strcmp(a[i],a[j])>0)
			{
				strcpy(b,a[i]);
				strcpy(a[i],a[j]);
				strcpy(a[j],b);
			}
		}
	}
	printf("\nThe sorted list is :");
	for(i=0;i<s;i++)
	{
		printf("\n%s",a[i]);
	}
	getch();
}
	