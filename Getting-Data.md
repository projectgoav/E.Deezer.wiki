# Getting Data

Most methods in E.Deezer return a **Book** of the requested type. A book contains the total number of items in the Deezer library that matches the method you called. 

To get data from the book you have to **read** it, by using the `read()` method. This method accepts 3 params:
- aStart -> Where you wish to start in the book
- aCount -> The number of items you wish, starting at aStart
- aCallback -> A callback function given the data requested.

The callback function is passed a **Page** which contains a list of the data requested and a reference to where the starting point is.

The example below shows how to obtain data from a search:

    //Assuming you have setup your DeezerClient
    //If not, see "Getting Started"
    
    //Perform the search
    var result = Client.SearchAlbums("Abba");

    //Wait for the task
    try { result.Wait(); }

    //Make sure to catch any exceptions that occur
    //An exception may be thrown if the request fails
    //or there is no active internet connection.
    catch(AggregateException ex) { Console.WriteLine(ex.GetBaseException().Message);  }

    //We have the Data - print the total number of results
    var book = result.Result.Data;
    Console.WriteLine(book.Total);


    //Read the book to get the first 25 items
    //Should print 0, as we're starting from the start
    book.Read(0, 25, (aPage) => { Console.WriteLine(aPage.Start); });

    book.Read(25, 50, (aNotherPage) => 
    { 
        //This will print out 25, as we're starting from the 25th Index
        Console.WriteLine(aNotherPage.Start);

        //Print out all items in the returned Page
        foreach(var item in aNotherPage.Data)
        {
            Console.WriteLine(item);
        }
    }