# Orchestrator
script to make dumb/untrusted LLMs unable to ruin your system by running dangerous commands as root
#
all untrusted command are only ran in a temporary server, only trusted and select commands from allowed-commands.txt are passed along to the system, optionally as root
