This tutorial aims at explaining how to port a simple application on top of Ker-ONE to handle partial reconfiguration

The following example aims at creating 3 tasks running on top of Ker-ONE in the user-space. 

The application is located in the user/src/app directory in the app.cc file. It is compiled in the user space and included in the user.elf executable file.

The compilation process to obtained the user.elf file is explained in another page : [[Compiling Ker ONE]]

The following code makes it possible to create 3 EC that can execute three thread functions, thread_function1(), thread_function2() and thread_function3(). This is performed in main_func().

````
void thread_function1 ()
{
	while (1){

		print ("USER: Task 1. \n\r");
		//HW_Task_Manager(0);// start PR HW IP 0
		Value_Out0 = SUM(1, Value_In1_TF1, Value_In1_TF2);
		sys_yield();
	}
}


void thread_function2 ()
{
	while (1){

		print ("USER: Task 2. \n\r");
		//HW_Task_Manager(1);// start PR HW IP 1
		Value_Out1 = SUM(2, Value_In2_TF1, Value_In2_TF2);
		sys_yield();
	}
}

void thread_function3 ()
{
	while (1){

		print ("USER: Task 3. \n\r");
		//HW_Task_Manager(1);// start PR HW IP 1
		Value_Out2 = SUM(3, Value_Out0, Value_Out1);
		sys_yield();
	}
}
EXTERN_C NORETURN
void main_func ()
{
	print 	("\r\n ************	User module is launched	 ************* \n\r");

	char new_stack[512]; 

	int i = 1;
	sys_create_ec (thread_function1, new_stack + i * 64, 0);
	i++;
	sys_create_ec (thread_function2, new_stack + i * 64, 0);
	i++;
	sys_create_ec (thread_function3, new_stack + i * 64, 0);
	i++;

	sys_create_ec (HW_Task_Manager_Bootloader, new_stack + i * 256, 3);


	/* Initialize interrupt handler */
	irq_init();

	/* Unmask interrupts */
	VM_IRQ_En();

	sys_reschedule();

	while (1) {}

}
````

