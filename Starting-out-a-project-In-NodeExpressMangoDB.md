Creating a New folder named the NodeExpressMangoDB and running the commands in core file


Command 1 npm init -y

![image](https://github.com/suryaprakashg18/7376222IT268/assets/153477837/2dd33068-5fb1-4ce4-b5b2-90ba2eeccc28)


Command 2 npm install express mongoose cors --save

![image](https://github.com/suryaprakashg18/7376222IT268/assets/153477837/499ad98d-d9d3-401d-b5f5-fb0019369f31)


Create a file named server.js and write the following code 



const express = require("express");
const cors = require("cors");

const app = express();

var corsOptions = {
  origin: "http://localhost:8081"
};

app.use(cors(corsOptions));

// parse requests of content-type - application/json
app.use(express.json());

// parse requests of content-type - application/x-www-form-urlencoded
app.use(express.urlencoded({ extended: true }));

// simple route
app.get("/", (req, res) => {
  res.json({ message: "Welcome to bezkoder application." });
});

// set port, listen for requests
const PORT = process.env.PORT || 8080;
app.listen(PORT, () => {
  console.log(`Server is running on port ${PORT}.`);
});


Running the File using command



![imge](https://github.com/suryaprakashg18/7376222IT268/assets/153477837/26aee577-b571-4dcd-9a2b-799c7f55022b)



OUTPUT:



![IMAGE](https://github.com/suryaprakashg18/7376222IT268/assets/153477837/4c240b8d-d549-4685-ad40-1d832cf99528)



Creating modals , controllers , routes , config folder , files and wrote the code for executing and game output is generated


![IMAGE](https://github.com/suryaprakashg18/7376222IT268/assets/153477837/9f6a24ed-8184-4982-8d16-d85cc224f44d)



