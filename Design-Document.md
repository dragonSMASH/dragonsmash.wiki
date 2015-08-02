# Overview

dragonSMASH is an massively multiplayer, real-time game with online-offline interaction. Players compete with users in the same area, and lay dragon eggs that, when hatched, deal damage to those users' dragons. Players gain points from laying eggs and damaging other users' dragons, and can use points to buy various dragons, items, and effects. The following sections describe in more detail the technical details of the project, and the design details of the game.

# Data Schema

## User

user personal
- id
- phone number
- email (optional)
- username

user data
- id
- user id
- location
- time
- money

user dragons
- id
- user id
- dragon id
- experience
- stats
- last laid time

## Dragon

dragon types
- id
- name
- base stats

## Effects

effect types
- id
- name
- description

dragon effects
- id
- user id
- dragon id
- effect id

## Egg

active eggs
- id
- user id
- dragon id
- location
- stats
- lays dragon type

# System Architecture

## Overview

## Server/API
We use a REST API. `register` and `login` return an authentication token as part of the response, and this token is required for every other type of request.

    POST         /<ver>/auth/register
    parameters:  username, password, phone, email
    response:    player_id, token

    POST         /<ver>/auth/login
    parameters:  username, password
    response:    token

    POST         /<ver>/auth/logout
    parameters:
    response:    message

    POST         /<ver>/users/update
    parameters:  latitude, longitude
    response:    message

    POST         /<ver>/dragons/lay
    parameters:  latitude, longitude, dragon
    response:    message

    GET          /<ver>/app/info
    parameters:  TODO
    response:    TODO

## Application

# Gameplay

## Setting up

Upon downloading the application and opening it for the first time, the user chooses a username and optionally enters an email. They are then given a dragon on the next page, and they may choose from several types of dragons each with unique base stats (health, regeneration, damage, area, lay time, cooldown time, fertility). After this, they are taken to the main application screen, where they can see their username, money, and a list of their dragons. Users start with no money (or some base amount) and their one dragon. They are now fully set up and a player in the game.

## Laying an egg

Next to each dragon in the user's list of dragon, there is either the time that the dragon can next lay an egg, or a button to lay an egg. If the user chooses to lay an egg, they are taken to a screen displaying all of the details (time, location, egg stats), which has a button to confirm the choice. If the choice is confirmed, it is logged, and all users within the area (including the original user) now receive a notification that they must leave the area.

The notification contains the lay time of the egg that was placed. A user can click on the notification, and this takes them to a screen in the application that contains a timer with the remaining time, as well as a map highlighting the user's location, the location where the egg was laid, and the damage radius. Should the user successfully leave the area in time, this is indicated in real time on the screen. However, should the user be caught in the area when the egg is done being laid, their dragons receive damage based on the distance to the egg, and stats of the egg and the user's dragons. If all of the user's dragons are knocked out, the user loses money and may suffer additional consequences as well.

The player that laid the egg, after this process is over, earns money based on how much damage was done to other players' dragons, and their dragon also receives experience. When a dragon earns enough experience, it levels up and earns points that can be put toward improving its various stats. The dragon that laid the egg is now on cooldown, and has a period of time before it can lay another egg.

In a rare occurrence, dragon eggs sometimes result in the birth of a new dragon, rather than dealing damage in an area. If this is the case, the player that laid the egg has the opportunity to claim the dragon if they have the capacity.