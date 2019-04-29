# Usage

<pre><code>Usage: ./agt command [options]

   command:
       search                   search repositories
       show                     show repository details
       clone                    clone repositories

   Search:
      Usage: ./agt search query [options]
      
      query                     query string to search
      -t, --topic               Search by topic
      -s, --sort                Choose sort type to sort results. **Allowed values are [stars, forks, updated]**
      -o, --order               Choose order type to order results. **Allowed values are [asc, desc]**
      -c, --clone               clone repository
      -r, --results             results list per page
      -p, --page                page number to read results from

   Show:
      Usage: ./agt show query [options]

      query                     full name of the repository i.e: **owner/repository_name** e.g: **bl4ckbo7/agt**
      -r, --readme              render readme document on the terminal
      -c, --clone               clone this repository

   Clone:
      Usage: ./agt clone [-f FILE | -l REPOLIST[REPOLIST...]]

      -f, --file                 path to text file with list of repositories. (Enter absolute path or relative path)
      -l, --list                 enter a list of full names of repositories. Example: **bl4ckbo7/agt bl4ckbo7/caesar-cipher subfinder/subfinder**

   Optional arguments:
      Usage: ./agt [options]

      -h, --help                 shows help message and exit
      -v, --version              shows program's version and exit
       

   
</code></pre>


