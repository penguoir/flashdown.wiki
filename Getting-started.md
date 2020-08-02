Installing
----------

    $ sudo gem install flashdown

This will install Flashdown.

Next, run

    $ flashdown init

This will create a new workspace, prompting you on where to create a new flashdown workspace.

Once this is done, you should have the following file structure:

    flashcards/      <-- whatever you called your folder
      config.yml
      flashdown.db
      example.fd

> **NOTE:** The `config.yml` file and the `flashdown.db` file **must** remain in the
project. They save your preferences as well as information between practise
sessions.

Now, let's see what a practise session looks like:

    $ flashdown practise

This will start a new practise session. Practise sessions will teach you new cards, and remind you of older cards.