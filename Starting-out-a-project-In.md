Creating a New folder named the NodeExpressMangoDB and running the commands in core file


Command 1 npm init -y

![image](https://github.com/suryaprakashg18/7376222IT268/assets/153477837/73c95bd5-5bc1-497d-b4df-5d5b8fc07a8e)


ommand 2 npm install express mongoose cors --save


![image](https://github.com/suryaprakashg18/7376222IT268/assets/153477837/0671ca7b-c546-4a3a-92c9-6a614936587e)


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


Command node server


![image](https://github.com/suryaprakashg18/7376222IT268/assets/153477837/749c783f-5ff3-454a-9cf8-191a54c8ed48)



output:

![image](https://github.com/suryaprakashg18/7376222IT268/assets/153477837/d91b22bc-ec4c-4431-a56c-71bfc7de417d)




Creating modals , controllers , routes , config folder , files and wrote the code for executing and game output is generated


![image](https://github.com/suryaprakashg18/7376222IT268/assets/153477837/506636f3-b3f8-4465-8e16-c6984d7ba637)



Trying out POST and GET Method in the POSTMan software



Post Method


![image](https://github.com/suryaprakashg18/7376222IT268/assets/153477837/73733f83-f878-45ca-a563-a18bd639e1e3)



MongoDB Image


![image](https://github.com/suryaprakashg18/7376222IT268/assets/153477837/29d59820-9f37-4426-b4f8-c653da92034d)


Get Method


POSTMan Image


![image](https://github.com/suryaprakashg18/7376222IT268/assets/153477837/be6423a3-1e45-4a9a-b4a8-4760a704070a)












