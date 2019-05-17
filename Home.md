Information

1. How to create pointer to entire array
		data_type (*var_name)[size_of_array];
		references::https://www.geeksforgeeks.org/pointer-array-array-pointer/
* int a; // An integer  
* int *a; // A pointer to an integer  
* int **a; // A pointer to a pointer to an integer  
* int a[10]; // An array of 10 integers  
* int *a[10]; // An array of 10 pointers to integers  
* int (*a)[10]; // A pointer to an array of 10 integers  
* int (*a)(int); // A pointer to a function a that takes an integer argument and returns an integer  
* int (*a[10])(int); // An array of 10 pointers to functions that take an integer argument and return an integer  

0x10 questions:
	https://rmbconsulting.us/Publications/CTest.pdf

Circular buffer without wasting the extra slot.

https://embeddedartistry.com/blog/2017/4/6/circular-buffers-in-cc



Good approach
700. Search in a Binary Search Tree
Instead of recursive approach, we can use the BST property and and use iterative approach

struct TreeNode *searchBST(struct TreeNode *root, int val)

 {

    struct TreeNode *p = root;

    while (p != NULL && p->val != val)
    {
        if (p->val > val) 
         {
            p = p->left;

        } 
      else
       {
            p = p->right;
        }
    }
    return p;
}


I2C Vs SPI

https://stackoverflow.com/questions/21848629/what-makes-spi-faster-than-i2c-protocol


https://barrgroup.com/Embedded-Systems/Training-Courses/Reliable-Multithreaded-Programming
https://barrgroup.com/Embedded-Systems/How-To/RTOS-Preemption-Multitasking