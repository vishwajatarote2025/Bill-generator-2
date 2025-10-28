#include <stdio.h>

   int main() {
    
    char name[10], num[10],prod1[10],prod2[10];
    int rate1,rate2,qty1,qty2,amt1,amt2,total;
    
    printf("Enter your Name= ");
    scanf("%s",name);
    printf("Enter your Mob no.= ");
    scanf("%s",num);
    printf("Enter product= ");
    scanf("%s",prod1);
    printf("Enter rate= ");
    scanf("%d",&rate1);
    printf("Enter quantity= ");
    scanf("%d",&qty1);
    amt1=rate1*qty1;
    printf("Amount=%d\n",amt1);

    printf("Enter product= ");
    scanf("%s",prod2);
    printf("Enter rate= ");
    scanf("%d",&rate2);
    printf("Enter quantity= ");
    scanf("%d",&qty2);
    amt2=rate2*qty2;
    printf("Amount=%d\n",amt2);
    total=amt1+amt2;
    printf("Total=%d",total);
    
    printf("\n\n-----------------------------------------------------------------\n                          S-MART\n-----------------------------------------------------------------\n");
    printf("\nName:%s",name);
    printf("\nMobile No.:%s\n",num);
    printf("FSSAI No.: 740316\nRETAIL INVOICE");
    printf("BILL NO: 9638\nBILL DATE: 06 Oct 2025\nTIME: 15:45");
    printf("\n\n.................................................................\n");
    printf("Product\t\t\t\tRate\t\t\tQty\t\t\tAmount\n");
    printf(".................................................................\n");
    printf("1)%s                  %d          %d         %d\n",prod1,rate1,qty1,amt1);
    printf("2)%s                  %d          %d         %d\n",prod2,rate2,qty2,amt2);
     
    printf(".................................................................\n");
    printf("         Net Amount              %d\n",total); 
    printf(".................................................................\n");
    printf("\n                    Payment Method-\n");
    printf("\n           😀Thank You ! Please visit again😀\n");
    
    
    return 0;
    
} 
