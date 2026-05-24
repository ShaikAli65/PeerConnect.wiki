# Welcome to the PeerConnect wiki

- Find the installation guide towards the right sidebar

PeerConnect is a peer-to-peer (P2P) data transfer and messaging application designed to work efficiently in local networks.

The primary goal of PeerConnect is to provide fast and efficient data transfers and messaging between peers without relying on centralized servers, making it highly suitable for scale networking setup.

## Features and Repository contents

* P2P Communication: Enables direct data transfer and messaging between peers, eliminating the need for centralized control.
* Local Network Optimization: Tuned for high-performance within local area networks (LANs).
* Protocols: Implements several distributed protocols to optimize communication and data sharing between peers.
* Uses Kademila DHT routing for discovery of peers and to maintain peer knowledge graph.
    - mulicast is also used for bootstrapping.
* High speed big file transfers directly to target peers with maximum bandwidth utilization
* A One-To-Many transfer feature for transfering data to multiple peers at once using PalmTree algorithm.
* Highly effective gossip algorithm implementations for message spreading in a connected peer network.
* Heavy use of python standard library to get things done avoiding many dependenices.
* Obviously, ability to perform messaging.
* Multiple user profiles can be maintained.
* Interface level isolation, users have to pick which interface should the application use. 
* Bandwidth throttling.
* A pretty good search algorithm for finding peers using their names.

This repository is still improving a lot and it would be great if you consider contributing to it.

## Motivation
When I am in my institute (doing my bachelors degree in computer science), a network outage occured and
I couldn't communicate with one of my friends, so then I started studying about computer networking with my friend
and got an idea to create a messaging application that does not depend on global internet and should be able to 
work without any single point of failure. (hence the name PeerConnect)

Then I got interest in p2p technology, started deep diving into peer to peer applications and its tech.

One more time, we are on a hilly region and the network is dead, some of them are lost in the trip and weren't able to 
communicate with other friends.

This repository doesn't provide a solution to that situation but If we are able to change the communication channel
to bluetooth and form a growing network graph, we can be able to relay messages to long distances without any internet.

There are many other applications that solve these problems on a production scale, but is this for the love of the computer networking game ;).

You can find a lot of programming methods, concepts and my thought process went through in 
writing this code in this wiki.

