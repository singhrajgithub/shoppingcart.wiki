Welcome to the shoppingcart wiki!


* Check if Node.js is being installed.
* Open command shell and install JSON server using npm install -g json-server. For more information check https://github.com/typicode/json-server.
* Post server installation start the JSON server. In my case as react app also runs on 3000 port by default I have modified the port to 4000 before starting JSON server.
* Run json-server --watch -p 4000 db.json . You can create a folder with name db and there you need to place db.json file in it.
* Go to the shoppingcart folder and open separate command shell and install all dependencies using npm install.
* Post npm install run npm start command to run react App. React app will run on http://localhost:3000/ where as JSON server would run on http://localhost:4000/ .
* Now you can use different functions available i.e. BookList, CreateNewBook, Search and CheckAllOrders option.
