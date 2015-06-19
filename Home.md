Welcome to the githubTree wiki!


notes on question asking on stackoverflow
---------

Analysing this question:

http://stackoverflow.com/questions/28678092/how-to-change-recursive-method-into-non-recursive-one-in-js/30822279?noredirect=1#comment49722309_30822279

> "I wrote a small code to load followers tree from GitHub."

in principle fine, but what is a 'followers tree'?  If your objective is unclear it is difficult for people to understand then it will be difficult for them to help you.  I would say "by 'followers tree' I mean if I specify a github user, I want to grab all their followers (depth 1), and then their followers' followers (depth 2), and then there followers' followers' followers (depth 3)" down to some specified depth.

> "It is working well for my recursive version but i cannot get my 'stack-que' version running."

fine, but again, what is a 'stack-que'?  The first comment on the question on SO included the comment "stack-que but what is that?".  The student does not respond to this comment.  I'm guessing the student meant 'stack-queue' and is using that as a way to refer to 'iterative'.  So perhaps it is partly a spelling issue and partly the student not knowing the common term?  Also, the comment from the SO person includes a couple of questions, so understandably perhaps the student missed the request for clarification, but this is unfortunate in a situation in which another person is volunteering their time to help.  In that context it's critical to carefully read everything the other person is asking, if you want to maximise the chances they will help you.  Spelling issues and not knowing the correct terminology are natural for novice developers, but the trick here is to consult with others to discover the correct spelling and terminology.  Don't think that trying to do that is a distraction from the 'real' work of solving the problem.  The real problem is 'communication'.  You MUST communicate effectively before you can get anything else done.

> "I receive my response after I finish my loop which is the problem ;my recursive solution uses the same loadFollowers method but because of its structure of calls it produces the desired tree." 

this is fine but it is kind of back to front for me.  I would specify what is working first, and not in a run on sentence.  The first half of this sentence is also confusing - it uses a passive clause that makes the whole thing difficult to read

> "Should I somehow switch async off in my call?" not an unreasonable question; however I'd leave this till the end - let's focus on showing both code and actual problem encountered first.

Next the code is shown - excellent!  However there are some issues:

1. indenting - the code is not indented properly making it difficult to read.  You absolutely MUST fix your code indenting before trying to fix anything else:
2. it contains unhelpful logging code
3. some variable names are a little obscure
4. the Node function is not shown
5. mismatched getter/setter in Node function


let's fix up the code so that it's presentable:

```javascript
function loadFollowerNetworkIteratively(user,depth,field){
  var toVisit = [];
  var visited =[];
  var current;
  var node;
  var initialNodeWithDepth = {node:node, depth:depth}

  toVisit.push(initialNodeWithDepth); 

  while (toVisit.length > 0){   
    current = toVisit.shift();
    node = current.node;
    if((visited.indexOf(node.info[field])===-1) && (current.depth > 0)){
      visited.push(node.info[field]);
      loadFollowers(current,field,function(){ 
        node.followers.forEach(function(follower){
          toVisit.push({node: follower, depth: current.depth-1});
        });
      });
    }  
  }
  return visited;  
}

function loadFollowers(user,field,callback){
  var anotherUser;
  var path = 'https://api.github.com/users/'+user.info[field]+'/followers';
  path += '?client_id=' + pass.client_id + '&client_secret='+pass.client_secret

  $.get(path,function(followers){
    followers.forEach(function(follower){ 
      another_user = new User(follower);
      user.addFollower(another_user);
      callback();
    };
  });
}

function User(){
  var followers = [];
  this.addFollower = function(follower){ followers.push(follower) };
  this.getFollowers = function(){ return followers};
};

function loadUser(username){
  var user = new User();
  var path = 'https://api.github.com/users/'+ username +'?client_id=' 
  path += pass.client_id + '&client_secret='+pass.client_secret
  $.get(path,function(user_reply){
      user.info = user_reply;
  });
  return user;
}

var startUser = loadUser('tansaku');
var iterativeFollowerListToDepthThree = loadFollowerNetworkIteratively(startUser, 3,'login');

console.log(JSON.stringify(iterativeFollowerListToDepthThree));

```

I haven't rigorously tested the code above, but I've done my best to use a few tricks to make it a little more concise (creating a javascript object on the fly instead of an array, using forEach etc.), and also, I've ensured that every single bit of code is included, and that all the code referred to is shown and that we also see the code being called and a result shown.

Now code gets mucky sometimes, you're in the middle of things, you don't know the tips and tricks, BUT you can ensure that all the necessary code is visible and that it will run as is.  But even more important is that you include the error message of the actual failing behaviour.


This is the absolutely critical portion.  Was there an error message?  How did the code fail?  In my response to the original question I included a screen shot of the failing behaviour:

http://i.stack.imgur.com/lbdTG.png

if the output is a stack trace in a terminal that can be included just as text, but it is absolutely critical that you include as much detail about the error as possible.

At my request, the student modified their post to include the link to their original code:

"github link is: https://github.com/marcinwal/myownnode.git and the code is in public/javascript/main.js file."

This is the saving grace of the post.  Since the information about the actual error and the full code is not present, having a link to the full repo of code allowed me to fully understand and diagnose the error, but don't rely on people being willing to do that; you are much more likely to get a positive response on your query if you include all that information up front in the post itself.  Always include the repo link of course, because there's always the danger that we might forget something important that a curious answerer can find for us.


-------

So how would I have written the question? Like this:

> For a given github user, I want to grab all their followers (depth 1), and then their followers' followers (depth 2), and then there followers' followers' followers (depth 3)" down to some specified depth.
> To help myself learn I've been experimenting with both a recursive and an iterative version.  My recursive version is working, but not my iterative version.  The iterative version seems to get stuck in an infinite loop.  The console output looks like this:

![console output](http://i.stack.imgur.com/lbdTG.png)

> Here's the iterative code that generates this issue

```javascript
function loadFollowerNetwork(user,depth,field){
  var toVisit = [];
  var visited =[];
  var current;
  var node;
  var initialNodeWithDepth = {node:node, depth:depth}

  toVisit.push(initialNodeWithDepth); 

  while (toVisit.length > 0){   
    current = toVisit.shift();
    node = current.node;
    if((visited.indexOf(node.info[field])===-1) && (current.depth > 0)){
      visited.push(node.info[field]);
      loadFollowers(current,field,function(){ 
        node.followers.forEach(function(follower){
          toVisit.push({node: follower, depth: current.depth-1});
        });
      });
    }  
  }
  return visited;  
}

function loadFollowers(user,field,callback){
  var anotherUser;
  var path = 'https://api.github.com/users/'+user.info[field]+'/followers';
  path += '?client_id=' + pass.client_id + '&client_secret='+pass.client_secret

  $.get(path,function(followers){
    followers.forEach(function(follower){ 
      another_user = new User(follower);
      user.addFollower(another_user);
      callback();
    };
  });
}

function User(){
  var followers = [];
  this.addFollower = function(follower){ followers.push(follower) };
  this.getFollowers = function(){ return followers};
};

function loadUser(username){
  var user = new User();
  var path = 'https://api.github.com/users/'+ username +'?client_id=' 
  path += pass.client_id + '&client_secret='+pass.client_secret
  $.get(path,function(user_reply){
      user.info = user_reply;
  });
  return user;
}

var startUser = loadUser('tansaku');
var iterativeFollowerListToDepthThree = loadFollowerNetwork(startUser, 3,'login');

console.log(JSON.stringify(iterativeFollowerListToDepthThree));

```

> Also available on my github repo here https://github.com/marcinwal/myownnode.git and the code is in public/javascript/main.js file

> However if we replace the iterative version of the loadFollowerNetwork function with this recursive version:

```javascript
function loadNetwork(node,depth,field){

  loadFollowers(node,field,function(){
  if (depth == 0){return;}
  for(var i=0; i < node.followers.length; i++){
    current = node.followers[i];
    id = current.info[field];
    if (networkAllUsers.indexOf(id)===-1)
    { 
      networkAllUsers.push(id);
      console.log(id);
      loadNetwork(current,depth-1,field);
    }  
  }});
}
```

> and then I get this output:

[INCLUDE IMAGE OR TEXT OF WORKING VERSION]

> I'm guessing it's something to do with the asynchronicity of the JavaScript calls, but I am not sure how to fix - any help much appreciated.