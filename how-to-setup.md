Starting from Scratch
-------------------------
First, assumptions: you have [buffalo](https://gobuffalo.io/en/docs/installation), [golang](https://www.gopherguides.com/courses/preparing-your-environment-for-go-development) (1.13 or greater) and git set up as well as have your ssh key in your settings on github.

[Clara](https://github.com/gobuffalo/clara) is a cool little helper that Mark Bates wrote to help with your buffalo development environment. To install it after your go and buffalo are set up simply run `go get -u github.com/gobuffalo/clara` and then once that is finished you can run `clara` and follow the instructions to make sure your system has all of the dependencies installed(npm, etc).

This is where we will `clone` the repo so goto which ever folder you want to develop in, and then clone the repo with the command `git clone git@github.com:mclark4386/dt_benchmark.git` (or use the gui if you perfer). This will pull down the entire code base into a new folder called `dt_benchmark`.

Pre-reqs to setting up
------------------------

You will need a PostgreSQL server running locally on your machine. If you have installed Docker on this machine (**recommended solution**) then you can simply open a new terminal, cd to the code base and run `docker-compose up db` and this set the full db stack up for you. (You can kill this process with ctrl+c or shutting down docker when you need/want to and then just run the command again to start it back up.)

If you can not get Docker install for some reason then you will need to install and setup the server yourself. Linux: use your package manager. MacOS: [Use this](https://postgresapp.com/). Windows: [Use this](https://www.enterprisedb.com/thank-you-downloading-postgresql?anid=1255712). When it asks about default username and password use `postgres` for both and if it asks about starting at boot say no... you can start it manually and then it will only be using resources when you need it for development.

Setting up the project to develop with it
-----------------------------------------

Run `go get -u -v github.com/gobuffalo/buffalo/buffalo` to install buffalo if you haven't.

Make sure you have yarn installed. If not install it [here!](https://yarnpkg.com/lang/en/docs/install/)

From inside the project directory run `buffalo setup`, assuming you have everything setup and the DB running this will do all of this **for you (YOU DO NOT NEED TO RUN THE FOLLOWING IF SETUP COMPLETES SUCCESSFULLY)**:
  * run `go mod tidy` to make sure you have all the dependencies set up properly
  * run `yarn install` to get your frontend stack set up for dev
  * create the DBs for dev and testing (`buffalo pop create -a`)
  * run `buffalo pop m up` so all migrations are run on the new DBs
So by the end up it you should be all set up and able to run `buffalo dev` and navigate your browser to [localhost:3000](http://localhost:3000) and get to the site running locally on your box!

At this point any changes you make should be detected and re-compiled in as you work^^


Please message me on discord if you run into any issues!

-Matt