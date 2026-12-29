# Array-
My c language daily practice 
#include <stdio.h>

int main()
{
    int a[5] = {10, 50, 30, 20, 40};
    int largest = a[0];
    int second = a[0];

    for(int i = 0; i < 5; i++)
    {
        if(a[i] > largest)
        {
            second = largest;
            largest = a[i];
        }
        else if(a[i] > second && a[i] != largest)
        {
            second = a[i];
        }
    }

    printf("Second Largest = %d", second);

    return 0;
}
