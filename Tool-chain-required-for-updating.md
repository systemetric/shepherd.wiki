This page is interned to give instructions on how to update shepherd/sheep from year to year.

If you are running Windows you will need to have Visual Studio 2017 or latter installed.
On Unix you need `make` and `gcc`.

* Open a terminal on a machine with accesss to the internet
* Get the latest copy of the website and shepherd:
    * `git clone https://github.com/systemetric/robocon-website`
    * `git clone https://github.com/systemetric/shepherd` (note must have an account which is a member of systemetric organsiation and has access to the shepherd). 

# Update the docs

* Update shepherd with the lastest docs: 
     * `cp robocon-website/docs/ shepherd2/sheepsrc/docs/ -r`
* Compile the docs
    * `cd shepherd2/sheepsrc/`
    * `sudo apt-get install npm`
    * `npm install`
    * `npm run vuepress:update`
    * `npm run vuepress:build`

This should create a built version of the docs in `shepherd/blueprints/staticroutes/docs`.

# Update sheep with new code changes

 * `sheepsrc> npm run build`

# Running shepherd

We use `pipenv` to manage the python dependencies and `npm` to manage our JS (and its derivitives) dependencies.

* `/> sudo apt-get install pipenv`
* `/> pipenv install`
* `/> pipenv shell` to enter the shepherd virtual environment
* `/> python app.py`
