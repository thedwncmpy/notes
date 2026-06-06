[TOC]

## terminal and finder

the terminal is a repl (read print eval loop). the way to think about what is happening on you computer in the simplest terms is you run a terminal program (ex. ghostty) and you have a bash (or zsh) shell instance.

> [!TIP] bash instance exist in the context of the files on your system. run 'pwd' to figure out where you are.

whether you are using the gui file explorer or a terminal they both reference the same underlying file system hence the reason they do not need to be synced.

### terminal commands

- man - lookup builtin function documentation.
- run-help or help - read about external command documentation.
- variable_name = $(executable command)|value - this will create a variable with the value that you gave it. variable denoted by '$'.

## file operations

grep - used to search a file or input stream with a particular pattern (regex) or word. to avoid special character being interpreted. if you don't specify a file as the second argument it will read from the stadard input.

- _'word/pattern'_- searches for words that start with pattern.
- _'word/pattern$'_- searches for words that end with pattern.

**useful flags**

- -A(number) - specifies the number of lines after the matched line you want to print.
- -B(number) - specifies the number of lines before the matched line you want to print.
- -C(number) - specifies the number of lines before+after the matched line you want to print.
- -c - case insensitve search
- -o - only print the parts that match

'>' redirect

'>>' append

## pager

the specific command is 'less' it essentially throws in you in a sandbox where you can navigate all of the content of a file w/o having to print it all to the screen.

## pipelines

this allows you to pass the output of one command to the input of another.

ex. cat file.txt | grep thedwncmpy

## script basics

as we learned from messing with the shell when can set the values of variables and echo them out denoted with the '$'. we can do all of those same operations but in a file and programmatically create some functionality. we can run a file by using the bash file. we can also remove the file extension by adding a sheband to the top of the file. lastly if we want to be able to run it using the ./file syntax we have to make it an executable using chmod.

**example** in this example we are expecting some sort of input of an unspecified amount. this handles all of the arguments that are passed to the script in the for of a list so that they may be looped over.

```bash

#!/usr/bin/env bash

# in this commented chunk we are checking if an argument is passed in [[]] is an expression. if it exist it save it to name if not it will prompt and same the value to name.

# if [[ -n $1 ]]; then
#   name=$1
# else
#   read -p "Enter your name: " name
# fi

for thing in "$@"; do
  echo "$thing"
done

```

### functions

functions are straightfoward compared to logical chunks (if, if else, for loops, etc). something about variables in scripts is that they are global so if you want to reuse a variable in the context of a function make sure to use the local command.

```bash

#!/usr/bin/env bash

greet() {
  local name=$1
  echo "hello $name"
}

for name in "$@"; do
 greet "$name"
done

```

### conditionals

```bash

#!/usr/bin/env bash

a=2
b=2

if [[ $a == $b ]]; then
  echo "$a a and b are the same"
  #echo '$a a and b are the same'
  #single quotes will not allow variable expansion
  #echo $a a and b are the same
  #multiple whitespaces will be lost
fi

c=2
d=3

if [[ $c != $d ]]; then
 echo 'c and d are not the same'
fi

if [[ -f sil:bash.md ]]; then
  echo 'sil:bash.md is a file and exist'
fi

```

apart from expressions you can also run commands and if they run succesfully they will evaluate to true oppisite otherwise.

```bash

#!/usr/bin/env bash

if ls; then
 echo "command ran successfully"
fi

```

### loops

```bash

#!/usr/bin/env bash

while [[ -f sil:bash.md  ]]; do
  echo 'looping'
  sleep 1
done


```

### for loops

```bash

#!/usr/bin/env bash
#the squiggy braces work similar to range in python
for thing in {a..f}
do
  echo "$thing"
done

max=5
#the double quotes put bash into math mode so that it can evaluate expressions/variables. you can't use the {} syntax with a variable.
for ((i = 0; i < max; i++)); do
  echo "$i"
done
```

### read

in the example below we are creating what is commonly referred to as a read loop. we can pipe into the file multiple ways.

- echo file | executable
- executeable < file
- < file executable

```bash
#!/usr/bin/env bash

# read -r foo
# echo "the note contains the following: $foo"

while read -r line; do
  echo "$line"
done
```

### first in depth example.

in the example below we are going to be accepting names and we are going to be saying hello to the ones that start with bs and ds. goodbye to all others. if no arguments are passed we are going to be erroring out.

```bash
#!/usr/bin/env bash

hello() {
    local s=$1
    echo "hello $s!"
}

goodbye() {
    local s=$1
    echo "goodbye $s!"
}
# $# how many arguments were passed?
# >&2 represents stderror
if (($# == 0)); then
    echo 'name required!' >&2
    exit 1
fi
# reminder that $@ gives all of the inputs in an array
for name in "$@"; do
    if [[ $name == d* ]]; then
        hello "$name"
    elif [[ $name == b* ]]; then
        hello "$name"
    else
        goodbye "$name"
    fi
done
```

### case statment

- ;; - this will make it so that cases statements will only match one.
- ;& - this will make it so that case statement will match all statements after the initial match (think of it as a waterfall after the first match it will match the rest of the cases).
- ;;& - it will run each case individually.

```bash
#!/usr/bin/env bash

s=$1

case "$s" in
  edwin) echo hey edwin ;;
  buddy) echo hey bud;;
  *) echo default;;
esac

```

### array indexing

```bash

#!/usr/bin/env bash

array=(for bar baz)
#copy an array
newarray=("${array[@]}")
#extending an array
newarray+=(buddy guy joe)
#echo "$array"
idx=0
echo "${array[$idx]}"
echo "${array[1]}"
echo "${array[2]}"
# for stringifying the elements of an array.
echo "${array[*]}"
# for if you want to print out each element individually.
echo "${array[@]}"
# if you want to print out the length of the string.
echo "${#array[@]}"
# traverse array in reverse order
# not supported in the current version of bash i have installed.
# echo "${array[-1]}"
```

### ifs variable

this is like changing the delimeter so that when you print out the array instead of being a default space it can be whatever you set it too. if its longer than one character, it will just take the first character.

```bash

#!/usr/bin/env bash

array=(foo bar baz 'hello world')

IFS=,
echo "array is ${array[*]}"

```

### command substitution

```bash

#!/usr/bin/env bash

whoami
echo `whoami`
echo `echo \`whoami\``
# preferred method
echo $(echo $(whoami))

edwinfun ()
{
  echo "hi"
}
# this function is running in a subshell
thing=$(edwinfun)

echo "thing is $thing"
```

### arithmetic

```bash

#!/usr/bin/env bash

# when doing math operations on strings if it can't be parsed into a zero it will be defaulted to 0.
thing=$((2+2))
echo "thing is $thing"

i=0
((i++))
echo "i is $i"

a=08
#this will print the string '08'
echo "$a"
#this will print the base 10 version of 8
echo $((10#$a))

```

### process substitution

```bash

#!/usr/bin/env bash

i=0
while read -r line; do
echo "$line"
((i++))
done < <(grep \# ./sil:bash.md)
# this allows us to pipe output directly into a command/ function

echo "found $i lines"
```

### arrays review

```bash
#!/usr/bin/env bash
# taking the arguments and strignifying them with a ',' as a delimeter.
process-indexed() {
	local arguments=("$@")
	echo "found: ${#arguments[@]} arguments"

	local IFS=,
	echo "${arguments[*]}"
}
# taking the arguments and adding them to a associative array where we are setting the argument as the key and the value to 1. we then take the associative array we created and we are getting the number of entries. this ultimately gives us a count of the number of unique arguments.
process-associative() {
	local arguments=("$@")
	echo "found: ${#arguments[@]} total arguments"

	declare -A unique
	local item
	for item in "${arguments[@]}"; do
		unique[$item]=1
	done

	echo "found: ${#unique[@]} unique arguments"
}
# we can take a list of commands and execute them. potentially dangerous running naked commands like this.
process-commands() {
	local arguments=("$@")
	echo "found: ${#arguments[@]} total arguments"

	local item
	for item; do
		echo "running command: $item"
		"$item" # hmmm
	done
}

cmd=$1
echo "script called with arguments: $*"
# if foo bar baz is past -> after the shift it becomes bar baz
shift
echo "script shifted to arguments: $*"
# switch case that passes the functions to the corresponding function.
case "$cmd" in
	indexed)
		process-indexed "$@"
		;;
	associative)
		process-associative "$@"
		;;
	commands)
		process-commands "$@"
		;;
	*)
		echo "unknown cmd: $cmd" >&2
		exit 1
		;;
esac
```

## tr & cut

given a csv file.

```csv
name, occupation
edwin, freelancer
```

- tr - translate characters (ex. echo $PATH | tr : '\n')
  we can run some commands to make it more legible. first thing we can do is translate the commas to tabs.

```text
# cat data.csv | tr , '\t'
name	 occupation
edwin	 freelancer
```

we can also extract a certain column if we are interested in only those values. -d is delimeter and -f stands for field (starting at 1).

```text
# cat data.csv | cut -d , -f 1
name
edwin
```

## more commands

1. sed - used for pattern matching so that you can replace sections or letters in a partiucalar expression.
2. grep - grep is used to find a pattern or world in a file or files.
3. awk - to me it can be used as a more powerful cut, that can also match on expressions.
4. sort - sorts the output
5. uniq - can filter down to just unique values, ex. flag -c to give the count of each uniq element.
6. wc - give the line, word, and character count of an output.
7. find - finds all of the files and files in subdirectories. can give certain flags to find certain types of files.

## bash arguments

change the behavior of how bash runs. if you run the script below with the bash -x, it will run in a debug type mode where you can see what lines are being executed and in what order. you can also use the -x and +x to have the behavior enabled on a particular section. simlar to the ifs variable you can update the ps4='[debug]: ', so that you can more clearly specify what the output means.

```bash
#!/usr/bin/env bash

first_name='john'
last_name='eddy'

full_name="$first_name $last_name"

if [[ $first_name == 'dave' ]]; then
	echo "oh hey it's dave"
fi

echo "Hello $full_name!"
```

### syntax checking

prior to running a script if want to check for any symatic errors you can run 'bash -n script'.

### undefined variables

if you want to check your script for underfined variables you can run bash with the -u flag and it will tell you.

### pipestatus

its important to know that status codes often deal with the last run command in a sequence of pipes. that means if it fails along the way but the last command is successful, you may think that it worked as intended. 'echo ${PIPESTATUS[*]}' this give the exit code of each segment of you pipe.

### time

if you want to time how long commands take you can use the 'time' command.

### sourcing

```bash
/lib/greeting
#!/usr/bin/env bash

hello (){
    echo "hello $1"
}

goodbye ()(
    echo "goodbye $1"
)

#if we can return we are being sourced, if we can't use return we are not being sourced.
if ! (return 2>/dev/null); then
    hello edwin
fi

/other-file
#!/usr/bin/env bash

source ./lib/greeting || exit 1

hello edwin
```

if you look closely at the functions in greeting you will see that one has {} and the other has (). the distinction is important, one runs in a subshell that does modify global scope and the other doesn't.

## return vs output

return codes are within the range of 0-255. if you return a value greature you will get some weird overflow behavior. if you want to pipe something to stdout >&1 and if your wnat to pipe to stderror >&2. another concept to note, if you have a function that both prints to stdout/error, if you are capturing the output it will be what was piped to stdout.

## parameter expansion

```bash

#!/usr/bin/env bash

s='edwin olives'
echo "${s}"
# get length of variable
echo "${#s}"
# capitalize first letter
echo "${s^}"
# capitalize all of the letters
echo "${s^^}"
# capitalize first letter if it matches
echo "${s^o}"
# capitalize a specific letter
echo "${s^^e}"
# capitalize the matching pattern
echo "${s^^[eo]}"

s='EDWIN OLIVES'
# tolower first letter
echo "${s,}"
# tolower entire string
echo "${s,,}"
# lower the matching pattern
echo "${s,,[eo]}"
```

## input

```bash

#!/usr/bin/env bash

# if not set or set to empty string
name=${1:-dave}
# if not set just take it from the env
name=${1:-$USER}
#required input
name=${1?}
# if none is provided the message will appear empty will work.
name=${1?You must supply a name}
#required input
name=${1:?}
# if none is provided the message will appear empty will  not work.
name=${1:?You must supply a name}
```

## replacement

```bash

#!/usr/bin/env bash

path=/home/dave/abc.txt

echo "$path" | tr a o
# single find and replace
echo "${path/a/o}"
# multiple find and replace
echo "${path//a/o}"

#essentially last segment
basename "$path"
# current directry and above
dirname "$path"

echo "${path}"
# delete everything up to the first /
echo "${path#*/}"
# same as above but starting from left
echo "${path%*/}"
# delete everything up to the last / in the string
echo "${path##*/}"
```

## subtrings/subarrays

```bash
s='dave eddy'

# "${s:start:how many character}"
echo "${s:0}"
echo "${s:1}"
echo "${s:2}"
echo "${s:3}"

# be mindful because :- is an operator that takes precident
echo "${s:-1}"
echo "${s: -1}"
echo "${s: -2}"

echo "${s:0:1}"
echo "${s:1:2}"
echo "${s:2}"
echo "${s:3:-1}"

# looping character by character
s='edwin'

len=${#s}

for ((i = 0; i < len; i++)); do
    c=${s:i:1} echo "$c"
done

#array expansion
arr=(foo bar baz)
# print out each element in the array each on their own line
printf '<%s>\n' "${arr[@]}"
# print out the element starting the index 1 and only print 1 item
printf '<%s>\n' "${arr[@]:1:1}"
# print out each but substitute a's for 1s
printf '<%s>\n' "${arr[@]/a/1}"
# print out each element but remove the b's from beginning of string
printf '<%s>\n' "${arr[@]#b}"
# print out each element but remove the z's from the end of strings
printf '<%s>\n' "${arr[@]%z}"
```

## array transformation

```bash
for arg in $*; do
echo "<$arg>"
done

for arg in "$*"; do
echo "<$arg>"
done

for arg in $@; do
echo "<$arg>"
done

for arg in "$@"; do
echo "<$arg>"
done
```

## glob

### basic globbing

- \*- will return anything that matches 1 or more
- ? - will match at list 1 character
- [letters] - it will match the characters, possibly patters that you specify

```bash
ls files/
bar.jpg  bar.txt  baz.jpg  baz.txt  foo.jpg  foo.txt

echo files/*
printf '%s\n' files/*

ls -1 files/*

ls -1 files/*.txt
ls -1 files/*.jpg

ls -1 files/foo.*
ls -1 files/bar.*

ls -1 files/ba?.txt

ls -1 files/ba[rz].txt
```

### advanced globbing

- +(thing) => /(thing)+/ - one or many
- ?(thing) => /(thing)?/ - one or zero
- \*(thing) => /(thing)\*/ - zero or many

```bash
set -H
shopt -s extglob

ls -1 files/*.txt
# everything that matches that isn't a .txt
ls -1 files/!(*.txt)
# match one or many times
ls -1 files/+(foo|bar).txt

@(thing)

# match anything with foo in it
ls files/+(foo).*
# strict match will not match fool.txt
ls files/@(foo).*

ls files/@(foo|bar).*
ls files/@(foo|ba?).*

```

### null glob

in the case where you are trying to glob a directory. if there is nothing that exist within it and you ls it it will print the nameofthedirectory/\*. in some cases you don't want this behavior you want to error out. for this case you can set the nullglob. this will make it so that if you try to perform an action on a glob that has not elements it will return 0 un length or blank.

> [!TIP] make sure that you only activiate this in particular cases. if you have it set, and lets say you ls glob and that glob has no matching values it would run ls on the current directory.

### dotglob

allows you to glob empty files. if you don't want to set this, you can just add a dot before and it will match (ex. directory/.\* -> will match the hidden files in directory). if you want to use the . notation make sure to have dotglob unset and nullglob set. why? you could likely get duplicate files, especially if you are using the '._' globbing with '_'.

## brace expansion

```bash
echo {hello,world}

echo "{hello,world}"
# output: hello world


echo my-file.{txt,jpg,mov}

filename='my-file'
# be mindful abouut where the "" are because if you wrap the {} it will be treated like a literal string.
echo "$filename."{txt,jpg,mov}
# output: my-file.txt my-file.jpg my-file.mov

# make script
filename='my-file'
array=("$filename."{txt,jpg,mov})

for item in "${array[@]}"; do
	echo "$item"
done

# make script
# this is a way to create all combinations
array=(/etc/{foo,bar,baz}/{1,2,3}.txt)
echo "${#array[@]} items"
for item in "${array[@]}"; do
	echo "$item"
done
```

```bash
echo files/{foo,bar,baz}.{jpg,txt}
# this will create all of the combinations of the files
touch files/{foo,bar,baz}.{jpg,txt}

printf '<%s>\n' files/*.txt

# explain that it doesn't have to exist - compare to ext glob


printf '<%s>\n' files/{foo,bar}.txt
printf '<%s>\n' files/@(foo|bar).txt

# a great example of checking the underlying file system using brace expansion so that we can file files that end in these extensions.

ls files/*.{txt,jpg}

# be mindful of the function that you are using with the curly expansion. printf will not look at the underlying file system it will just print the combination whereas ls will check the file system.

mkdir empty
ls empty/*.{txt,jpg}
printf '<%s>\n' empty/*.{txt,jpg}
```

### numeric expansion

```bash
# Numeric Brace Expansion
# {start..end..step}
echo {1,2}
echo {1..2}
echo {1..20}
echo {5..10}
echo {10..5}
echo {1..100..5}

seq 1 10
seq 1 20
seq 5
seq 1 20 5 # wrong
seq 1 5 20 # wrong

for i in $(seq 1 10); do
	echo "$i"
done

for i in {1..10}; do
echo "$i"
done

---

for i in foo {1..4} {8..10} bar; do
echo "$i"
done

for i in {1..10..3}; do
echo "$i"
done

# variables dont work in {}
max=4
for i in {1..$max}; do
	echo "$i"
done

max=4
for i in $(seq 1 "$max"); do
echo "$i"
done

# if you want to go up to a certain value make sure to use the c style of loop
max=4
for ((i = 1; i <= max; i++)); do
echo "$i"
done
```

## printf

```bash
s='hello world'

echo "$s"

printf "$s" # wrong

# if this is being defined by another data source you may want to protect yourself by ensuring its a string through formatting.

printf '%s\n' "$s" # right

printf '>>> the string is: %s!! <<' "$s"

# pad 5 characters and right justify
printf '%5s %5s\n' hello world
hello world
printf '%5s %5s\n' a b
    a     b
# left justify -
printf '%-5s %-5s\n' a b
a     b
# first argument represents the amount of padding, while the second is the actual value we are going to print
printf '>>%*s<<\n' 20  dave
#>>                dave<<

# %d format a number
printf '%d\n' 55
55
printf '%5d\n' 55
   55
printf '%-5d\n' 55
55
# we can also change the padding character.
printf '%05d\n' 55
00055

printf '%d\n' hello
-bash: printf: hello: invalid number
0
printf '%d\n' 05
5
printf '%d\n' 06
6
printf '%d\n' 07
7
printf '%d\n' 08
-bash: printf: 08: invalid octal number
0
# check exit code

printf '%d\n' 09
-bash: printf: 09: invalid octal number
0
printf '%d\n' 010
8
printf '%d\n' 011
9
printf '%d\n' 0xff
255


# reformat given input in a way thats safe to pass
printf '%q\n' 'foo$bar'
foo\$bar

# the second argument is a hex newline
printf 'hello%bworld\n' '\x0a'
hello
world
```

## date

```bash
datefmt='%m/%d/%Y %H:%M:%S'
date "+$datefmt"

# if you have more than one argument make sure to pass -1 to the date variable so that it gets the current time.

printf "%($datefmt)T\n" -1
date +'the time is %H:%M:%S'


printf '%T\n'
printf '%()T\n'
printf '%(%H:%M:%S)T\n' -1

printf '%(%H:%M:%S)T\n' -2
printf '%(%H:%M:%S)T\n' 0
printf '%(%H:%M:%S)T\n' 5000

date +%s
printf '%(%s)T\n' -1
printf -v var '%(%s)T\n' -1
# save the time to the variable var
echo $EPOCHSECONDS
echo $EPOCHREALTIME
```

## regex

bash supports regular expressions. not a comprehensive section just some useful examples.

```bash
# intro to regex
#!/usr/bin/env bash

# we are defining a regex pattern that starts with d or j followed by any amount of characters.
re='^(d|j).*$'
input='dave'

if [[ $input =~ $re ]]; then
	echo match

    # did it match or not?
	printf '%s\n' "${BASH_REMATCH[@]}"
    # match - did it regex match or not
    # dave - what string matched
    # d - the first part of the matching string

else
	echo no match
fi

# have
fun family party - 2022-10-31.jpg
not fun enemy party - 2022-11-27.jpg
# want
2022-10-31: fun family party
2022-11-27: not fun enemy party

# for our use case
# fine version
#!/usr/bin/env bash

for f in ./images/*; do
    bname=$(basename "$f")
    # get the first part of the filename
	name=$(echo "$bname" | cut -d - -f 1)
    # get the second part of filename but notice the 2- this means grab everything after the second hyphen
    #xargs also remove extra whitespace
    date=$(echo "$bname" | cut -d - -f 2- | cut -d . -f 1 | xargs echo)

	echo "$date: $name"
done

# useing regex
#!/usr/bin/env bash
# (1) match anything up to a / (2) match anything up until a hypen (3) match the date (4)match the extension
regex='^.*\/(.*) - ([0-9]{4}-[0-9]{2}-[0-9]{2})\..*$'
for f in ./images/*; do
	if ! [[ $f =~ $regex ]]; then
		echo "$f didn't match pattern"
		continue
	fi

	name=${BASH_REMATCH[1]}
	date=${BASH_REMATCH[2]}
	echo "$date: $name"
done
```

## mapfile

- -t: trim whitespace
- -n <number>: read a certain amount of -n <number>: read a certain amount of lines
- -C <function> -c <number>: you can call a callback with a specific set of lines or just one.

```bash
#!/usr/bin/env bash

array=()

# read file into array
while read -r line; do
	array+=("$line")
done < data.txt

# print array
printf '<%s>\n' "${array[@]}"

# same thing but using mapfile

#!/usr/bin/env bash

mapfile array < data.txt

# print array
printf '<%s>\n' "${array[@]}"
```

## test vs [[

```bash
#!/usr/bin/env bash

if test -f foo.jpg; then
	echo foo.jpg exists
fi

#!/usr/bin/env bash

if [ -f foo.jpg ]; then
	echo foo.jpg exists
fi

#!/usr/bin/env bash

if [[ -f foo.jpg ]]; then
	echo foo.jpg exists
fi

#!/usr/bin/env bash

f='test.jpg'
if [[ $f == *.jpg ]]; then
	echo "$f is a jpg file"
    #passes
else
	echo "$f is not a jpg file"
fi

#!/usr/bin/env bash

f='test.jpg'
if [ $f == *.jpg ]; then
	echo "$f is a jpg file"
else
	echo "$f is not a jpg file"
    # fails: if the file doesnt exist, but also errors out if multuple jpg exist in the directory because the wildcard matches them all.
fi

#!/usr/bin/env bash

f='test.jpg'
# testing for a file that is literally called '*.jpg'
if [[ $f == '*.jpg' ]]; then
	echo "$f is *.jpg"
else
	echo "$f is not LITERALLY *.jpg"
fi

#numbers

#!/usr/bin/env bash

a=9
b=10

# this does a comparison based on strings.
if [[ $b > $a ]]; then
	echo "$b is greater than $a"
else
	echo "uh oh"
fi

# fixes

#!/usr/bin/env bash

a=9
b=10

if [[ $b -gt $a ]]; then
	echo "$b is greater than $a"
else
	echo "uh oh"
fi

#!/usr/bin/env bash

a=9
b=10

if ((b > a)); then
	echo "$b is greater than $a"
else
	echo "uh oh"
fi
```

## special strings

```bash

echo 'hello $USER'
# output: hello
echo "hello $USER"
# output: hello

echo 'hello\nworld'
# output: hello\nworld
echo -e 'hello\nworld'
# output: hello
#         world

msg='hello\nworld'
echo "$msg"
# output: hello\nworld
msg=$'hello\nworld'
echo "$msg"
# output: hello
#         world

echo $'foo\nbar'
echo $'foo\tbar'
echo $'foo\vbar'
echo $'foo\b\b\bbar'
```

## trap

- DEBUG: fires before every simple command.
- RETURN: fires every time a function or sourced script finishes.
- EXIT: fires when the script is about to end.
- ERR: fires whenever a command fails.

```bash
#!/usr/bin/env bash

cleanup() {
	echo cleanup function running
}

# attaches the function to the exist so that it runs on exit
trap cleanup exit

echo script starting
echo ...
echo script done

#!/usr/bin/env bash

cleanup() {
	echo cleanup function running
}

trap cleanup exit

echo script starting
echo ...
echo script done
exit 1

#!/usr/bin/env bash

cleanup() {
	echo cleanup function running
	exit 2
}

trap cleanup exit

echo script starting
echo ...
echo script done
exit 1

#!/usr/bin/env bash

my-func() {
	echo "[DEBUG] running: $BASH_COMMAND"
}

trap my-func debug

echo script starting
echo ...
echo script done
exit 1

#!/usr/bin/env bash

my-func() {
	echo "hello world"
}

trap my-func SIGINFO || exit 1

while true; do
	sleep 1
	echo running
done
```

## pipes

pipes are unique in the sense that they block until they read or get some sort of information. to make a pipe you have the use the mkfifo command. when you read from the pipe it will hang (wait for input) and you can feed it data.

```text
mkfifo pipe

cat pipe
# hello

echo hello > pipe
```

```bash

#!/usr/bin/env bash

# this function is going to block until it recieves input
while read -r line; do
	echo "[read line] $line"
done < pipe

# if you want to read more than one thing
#!/usr/bin/env bash

while true; do
	while read -r line; do
		echo "[read line] $line"
	done < pipe
done

# automated writer
#!/usr/bin/env bash

name=$1

while true; do
	sleep 3
	echo "[client $name] hello" > pipe
done

# all in one solution
#!/usr/bin/env bash

exec {fd}<>pipe

client() {
	local name=$1

	while true; do
		sleep 3
		echo "[client $name] hello" >&$fd
	done
}

client foo &
client bar &
client baz &

while read -r -u "$fd" line; do
	echo "[read line] $line"
done
```
