Функция удаления информации о книге ******deletE()****** принимает на
вход два аргумента: указатель на массив структур (Book** &books) и количество элементов в массиве (int &leng).
``` haxe
void deletE(Book** &books, int &leng)
{
	Book** tmp = new Book*[leng - 1];
	int p = 0;
	int del = 0;
	do
	{
		printf("Имеется информация о %d книгах. Какую из них по счету вы хотите удалить?\n", leng);
		char c = '\0';
		while (scanf_s("%d%c", &del, &c, 1) != 2 || c != '\n')
		{
			printf("Имеется информация о %d книгах. Какую из них по счету вы хотите удалить?\n", leng);
			while (getchar() != '\n');
		}
	} while ((del < 1) || (del > leng));
	del--;
	for (int i = 0; i < leng; i++)
	{
		if (i == del)
		{
			delete[] books[del]->author;
			delete[] books[del]->title;
			delete[] books[del];
		}
		else
		{
			tmp[p] = books[i];
			p++;
		}

	}
	printf("Информация о книге удалена");
	leng--;
	delete[] books;
	books = tmp;
}