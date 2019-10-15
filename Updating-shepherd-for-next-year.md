This page is intened to give instructions on how to update shepherd from year to year.

To update the docs
* Open a terminal on a machine with accesss to the internet
* Get the latest copy of the website and shepherd:
    * `git clone https://github.com/systemetric/robocon-website`
    * `git clone https://github.com/systemetric/shepherd` (note must have an account which is a member of systemetric organsiation and has access to the shepherd). 
* Update shepherd with the lastest docs: 
     * `cp robocon-website/docs/ shepherd2/sheepsrc/docs/ -r`
* Compile the docs
    * `cd shepherd2/sheepsrc/`
    * `sudo apt-get install npm`
    * `npm install`
    * `npm run vuepress:update`
    * `npm run vuepress:build`

This should create a built version of the docs in `shepherd/blueprints/staticroutes/docs`.