Command 1 npm init -y



![image](https://github.com/suryaprakashg18/7376222IT268/assets/153477837/ccfbe312-3409-4238-8523-711b0a8db602)

Command 2 npm install express mongoose cors --save


![image](https://github.com/suryaprakashg18/7376222IT268/assets/153477837/b6730329-e2ed-4ba4-9349-9043297511fd)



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




Command node server


![image](https://github.com/suryaprakashg18/7376222IT268/assets/153477837/3439644d-dcdb-412c-9d2c-ebc7dd8fbe6d)



OUTPUT:

![IMAGE](https://github.com/suryaprakashg18/7376222IT268/assets/153477837/1187688e-c6a4-45c7-a648-756cb858e8a8)

