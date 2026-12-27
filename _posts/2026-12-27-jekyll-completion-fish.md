---
layout: post
title: Jekyll completion for fish
---

Nothing much here for now. Mainly spend time setting up this whole site.  
Anyway here is my (terrible very-no-optimised) completions for jekyll in fish:

[jekyll.fish](/assets/dl/jekyll.fish)

```shell

# Fish completion for jekyll.
# Technicaly under the same licence as jekyll since the help text is copied.
# I don't give a fuck bout this. Original by Kabab33 <kabab33@kabab33.nl>, lmk if needs updating. I would porbably not realise on my end.

complete jekyll -f

# The randomness of finishing sentences with a `.` is concistent wth the help
# Made for jekyll 4.4.1

complete jekyll -x -s h -l help -d "Show the help message"
complete jekyll -s v -l version -d "Print the name and version"
complete jekyll -x -l profile -d "Generate a Liquid rendering profile"
complete jekyll -x -s t -l trace -d "Show the full backtrace when an error occurs"


complete jekyll -F -r -s s -l source -d "Source directory (defaults to ./)"
complete jekyll -F -r -s d -l destination -d "Destination directory (defaults to ./_site)"
complete jekyll -F -r -s p -l plugins -d "Plugins directory (defaults to ./_plugins)"
complete jekyll -F -r -l layouts -d "Layouts directory (defaults to ./_layouts)"


complete jekyll -x -n __fish_use_subcommand -a compose # The help messages shows no description. So we neither.
complete jekyll -x -n __fish_use_subcommand -a docs
complete jekyll -x -n __fish_use_subcommand -a import
complete jekyll -x -n __fish_use_subcommand -a "build b" -d "Build your site"
complete jekyll -x -n __fish_use_subcommand -a clean -d "Clean the site (removes site output and metadata file) without building."
complete jekyll -F -r -n __fish_use_subcommand -a new -d "Creates a new Jekyll site scaffold in PATH"
complete jekyll -F -r -n __fish_use_subcommand -a new-theme -d "Creates a new Jekyll theme scaffold"
complete jekyll -x -n __fish_use_subcommand -a "serve server s" -d "Serve your site locally"
complete jekyll -x -n __fish_use_subcommand -a "doctor hyde" -d "Search site and print specific deprecation warnings"

# BUG: Subcommands infinitly chooseable?
complete jekyll -x -n __fish_use_subcommand -a help -d "Show the help message, optionally for a given subcommand."
complete jekyll -x -n "__fish_seen_subcommand_from help" -a compose -d "Show the help message for compose."
complete jekyll -x -n "__fish_seen_subcommand_from help" -a docs -d "Show the help message for docs."
complete jekyll -x -n "__fish_seen_subcommand_from help" -a import -d "Show the help message for import."
complete jekyll -x -n "__fish_seen_subcommand_from help" -a build -d "Show the help message for build."
complete jekyll -x -n "__fish_seen_subcommand_from help" -a clean -d "Show the help message for clean."
complete jekyll -x -n "__fish_seen_subcommand_from help" -a new -d "Show the help message for new."
complete jekyll -x -n "__fish_seen_subcommand_from help" -a new-theme -d "Show the help message for new-theme."
complete jekyll -x -n "__fish_seen_subcommand_from help" -a serve -d "Show the help message for serve."
complete jekyll -x -n "__fish_seen_subcommand_from help" -a doctor -d "Show the help message for doctor."
complete jekyll -x -n "__fish_seen_subcommand_from help" -a help -d "Show the help message for help."


# Build & clean spesific
complete jekyll -x -n "__fish_seen_subcommand_from build; or __fish_seen_subcommand_from b; or __fish_seen_subcommand_from clean" -s b -l baseurl -d "Serve the website from the given base URL"
complete jekyll -F -r -n "__fish_seen_subcommand_from build; or __fish_seen_subcommand_from b; or __fish_seen_subcommand_from clean" -l config -d "Custom configuration file"
complete jekyll -F -r -n "__fish_seen_subcommand_from build; or __fish_seen_subcommand_from b; or __fish_seen_subcommand_from clean" -s s -l source -d "Custom source directory"
complete jekyll -x -n "__fish_seen_subcommand_from build; or __fish_seen_subcommand_from b; or __fish_seen_subcommand_from clean" -l future -d "Publishes posts with a future date"
complete jekyll -x -n "__fish_seen_subcommand_from build; or __fish_seen_subcommand_from b; or __fish_seen_subcommand_from clean" -l limit_posts -d "Limits the number of posts to parse and publish"
complete jekyll -n "__fish_seen_subcommand_from build; or __fish_seen_subcommand_from b; or __fish_seen_subcommand_from clean" -s w -l watch -d "Watch for changes and rebuild"
complete jekyll -n "__fish_seen_subcommand_from build; or __fish_seen_subcommand_from b; or __fish_seen_subcommand_from clean" -l no-watch -d "Do not watch for changes and rebuild"
complete jekyll -n "__fish_seen_subcommand_from build; or __fish_seen_subcommand_from b; or __fish_seen_subcommand_from clean" -l force_polling -d "Force watch to use polling"
complete jekyll -n "__fish_seen_subcommand_from build; or __fish_seen_subcommand_from b; or __fish_seen_subcommand_from clean" -l lsi -d "Use LSI for improved related posts"
complete jekyll -n "__fish_seen_subcommand_from build; or __fish_seen_subcommand_from b; or __fish_seen_subcommand_from clean" -s D -l drafts -d "Render posts in the _drafts folder"
complete jekyll -n "__fish_seen_subcommand_from build; or __fish_seen_subcommand_from b; or __fish_seen_subcommand_from clean" -l unpublished -d "Render posts that were marked as unpublished"
complete jekyll -n "__fish_seen_subcommand_from build; or __fish_seen_subcommand_from b; or __fish_seen_subcommand_from clean" -l disable-disk-cache -d "Disable caching to disk in non-safe mode"
complete jekyll -n "__fish_seen_subcommand_from build; or __fish_seen_subcommand_from b; or __fish_seen_subcommand_from clean" -s q -l quiet -d "Silence output."
complete jekyll -n "__fish_seen_subcommand_from build; or __fish_seen_subcommand_from b; or __fish_seen_subcommand_from clean" -s V -l verbose -d "Print verbose output."
complete jekyll -n "__fish_seen_subcommand_from build; or __fish_seen_subcommand_from b; or __fish_seen_subcommand_from clean" -s I -l incremental -d "Enable incremental rebuild."
complete jekyll -n "__fish_seen_subcommand_from build; or __fish_seen_subcommand_from b; or __fish_seen_subcommand_from clean" -l strict_front_matter -d "Fail if errors are present in front matter"
complete jekyll -n "__fish_seen_subcommand_from build; or __fish_seen_subcommand_from b; or __fish_seen_subcommand_from clean" -l safe -d "Safe mode (defaults to false)"
complete jekyll -F -r -n "__fish_seen_subcommand_from build; or __fish_seen_subcommand_from b; or __fish_seen_subcommand_from clean" -l layouts -d "Layouts directory (defaults to ./_layouts)"
complete jekyll -n "__fish_seen_subcommand_from build; or __fish_seen_subcommand_from b; or __fish_seen_subcommand_from clean" -s t -l trace -d "Show the full backtrace when an error occurs"


# Compose spesific, jea repeats.
complete jekyll -n "__fish_seen_subcommand_from compose" -l safe -d "Safe mode (defaults to false)"
complete jekyll -F -r -n "__fish_seen_subcommand_from compose" -l layouts -d "Layouts directory (defaults to ./_layouts)"
complete jekyll -n "__fish_seen_subcommand_from compose; or __fish_seen_subcommand_from help" -s t -l trace -d "Show the full backtrace when an error occurs"

# Doctor only
complete jekyll -n "__fish_seen_subcommand_from doctor; or __fish_seen_subcommand_from hyde; or __fish_seen_subcommand_from help" -s t -l trace -d "Show the full backtrace when an error occurs"
complete jekyll -n "__fish_seen_subcommand_from doctor; or __fish_seen_subcommand_from hyde" -l safe -d "Safe mode (defaults to false)"

# Import only
complete jekyll -n "__fish_seen_subcommand_from import" -l safe -d "Safe mode (defaults to false)"
complete jekyll -F -r -n "__fish_seen_subcommand_from import" -l layouts -d "Layouts directory (defaults to ./_layouts)"
complete jekyll -n "__fish_seen_subcommand_from import" -s t -l trace -d "Show the full backtrace when an error occurs"

# Docs only
complete jekyll -n "__fish_seen_subcommand_from docs" -l safe -d "Safe mode (defaults to false)"
complete jekyll -n "__fish_seen_subcommand_from docs" -s t -l trace -d "Show the full backtrace when an error occurs"

# New only
complete jekyll -n "__fish_seen_subcommand_from new" -l safe -d "Safe mode (defaults to false)"
complete jekyll -n "__fish_seen_subcommand_from new" -s t -l trace -d "Show the full backtrace when an error occurs"
complete jekyll -n "__fish_seen_subcommand_from new" -l force -d "Force creation even if PATH already exists"
complete jekyll -n "__fish_seen_subcommand_from new" -l blank -d "Creates scaffolding but with empty files"
complete jekyll -n "__fish_seen_subcommand_from new" -l skip-bundle -d "Skip 'bundle install'"
complete jekyll -F -r -n "__fish_seen_subcommand_from new" -l layouts -d "Layouts directory (defaults to ./_layouts)"


# New-theme
complete jekyll -n "__fish_seen_subcommand_from new-theme" -l code-of-conduct -s c -d "Include a Code of Conduct. (defaults to false)"
complete jekyll -n "__fish_seen_subcommand_from new-theme" -s t -l trace -d "Show the full backtrace when an error occurs"

# serve
complete jekyll -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -l safe -d "Safe mode (defaults to false)"
complete jekyll -F -r -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -l layouts -d "Layouts directory (defaults to ./_layouts)"
complete jekyll -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -s t -l trace -d "Show the full backtrace when an error occurs"
complete jekyll -F -r -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -l config -d "Custom configuration file"
complete jekyll -x -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -l future -d "Publishes posts with a future date"
complete jekyll -x -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -l limit_posts -d "Limits the number of posts to parse and publish"
complete jekyll -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -s w -l watch -d "Watch for changes and rebuild"
complete jekyll -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -l no-watch -d "Do not watch for changes and rebuild"
complete jekyll -x -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -s b -l baseurl -d "Serve the website from the given base URL"
complete jekyll -x -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -s b -l force_polling -d "Force watch to use polling"
complete jekyll -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -l lsi -d "Use LSI for improved related posts"
complete jekyll -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -s D -l drafts -d "Render posts in the _drafts folder"
complete jekyll -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -l unpublished -d "Render posts that were marked as unpublished"
complete jekyll -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -l disable-disk-cache -d "Disable caching to disk in non-safe mode"
complete jekyll -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -s q -l quiet -d "Silence output."
complete jekyll -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -s V -l verbose -d "Print verbose output."
complete jekyll -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -s I -l incremental -d "Enable incremental rebuild."
complete jekyll -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -l strict_front_matter -d "Fail if errors are present in front matter"
complete jekyll -F -r -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -l ssl-cert -d "X.509 (SSL) certificate."
complete jekyll -x -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -s H -l host -d "Host to bind to"
complete jekyll -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -s o -l open-url -d "Launch your site in a browser"
complete jekyll -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -s B -l detach -d "Run the server in the background"
complete jekyll -x -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -l ssl-key -d "X.509 (SSL) Private Key."
complete jekyll -x -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -s P -l port -d "Port to listen on"
complete jekyll -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -l show-dir-listing -d "Show a directory listing instead of loading your index file."
complete jekyll -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -l skip-initial-build -d "Skips the initial site build which occurs before the server is started."
complete jekyll -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -s l -l livereload -d "Use LiveReload to automatically refresh browsers"
complete jekyll -x -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -l livereload-ignore -d "GLOB1[,GLOB2[,...]]  Files for LiveReload to ignore. Remember to quote the values so your shell won't expand them" # Using -F here would only work for one file. I think.
complete jekyll -x -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -l livereload-min-delay -d "Minimum reload delay in seconds"
complete jekyll -x -n "__fish_seen_subcommand_from s; or __fish_seen_subcommand_from serve; or __fish_seen_subcommand_from server" -l livereload-max-delay -d "Maximum reload delay in seconds"
```
