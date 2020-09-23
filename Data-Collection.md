For collecting Irish Folk Tunes, I used the following resources -

- [Henrik Norbeck's ABC Book](http://www.norbeck.nu/abc/book/book.asp?book=2) -> 365 Double Jigs from Capt. Francis ONeil's Dance Music of Ireland
-  [TheSession Data Dump](https://github.com/adactio/TheSession-data) -> Collection of Irish tunes from [thesession.org](https://thesession.org/)

From these resources, I was able to obtain a decent number of tunes. However, ABC tunes are usually packaged with a lot of metadata which is irrelevant within the context of deep learning. So after downloading the raw data, I extract **key**, **rhythm**, **meter** and the ABC tune itself, and store it within a CSV file. Further, I normalize the key names and remove whitespaces and newlines across all the tunes.

I create different CSV files to contain different sub-collections of tunes. The sub-collections of tunes that I use are provided below.

- [365 Double Jigs - ONeil's Dance Music of Ireland](https://drive.google.com/file/d/1dHmJBkEq7pLqXl_VvJaRXCfDEJOSGS02/view?usp=sharing)
- [All tunes in 6/8 Meter from TheSession Data Dump](https://drive.google.com/file/d/1h_YHNiVjtLsVKdbQZFlOiq0P878Iylj4/view?usp=sharing)
- [All tunes from TheSession Data Dump](https://drive.google.com/file/d/1wr4fkWStMjCt4fcbGZOACaQqAR0XoNLd/view?usp=sharing)

These CSV files are further used for creation of datasets by feeding them into the preprocessing pipeline. You can read more about the next steps [here](https://github.com/richhiey1996/AI-Music-Generation-Challenge-2020/wiki/Preprocessing).