# Overview

dragonSMASH is an massively multiplayer, real-time game with online-offline interaction. Players compete with other players locally, and lay dragon eggs that, when hatched, deal damage to others' dragons. Players gain points from laying eggs and damaging others' dragons, and can use points to buy various dragons, items, and effects. The following sections describe in more detail the technical details of the project, and the design details of the game.

# Data Schema

## Player

    Player
    - id
    - user
    - phone
    - username
    - email
    - auth_token

    PlayerData
    - id
    - player
    - location
    - money

    PlayerDragon
    - id
    - player
    - base_dragon
    - experience
    - last_laid
    - effect
    - stats

## Dragon

    Dragon
    - id
    - name
    - base stats

## Effects

    Effect
    - id
    - name
    - description

## Egg

    Egg
    - id
    - player
    - dragon
    - location
    - lays_dragon_type
    - time
    - stats

# System Architecture

## Overview

## Server/API
We use a REST API. `register` and `login` return an authentication token as part of the response, and this token is required for every other type of request.

    POST         /api/<ver>/auth/register/
    parameters:  username, password, phone, email, latitude, longitude
    response:    player_id, token

    POST         /api/<ver>/auth/login/
    parameters:  username, password
    response:    token

    POST         /api/<ver>/auth/logout/
    parameters:
    response:    message

    POST         /api/<ver>/users/update/
    parameters:  latitude, longitude
    response:    message

    POST         /api/<ver>/dragons/lay/
    parameters:  latitude, longitude, dragon
    response:    message

    GET          /api/<ver>/app/info/
    parameters:  TODO
    response:    TODO

## Application

# Gameplay

## Setting up

Upon downloading the application and opening it for the first time, the player enters a username, password, phone number, and optionally enters an email. They are then given a dragon on the next page, and they may choose from several types of dragons each with unique base stats (health, regeneration, damage, area, lay time, cooldown time, fertility). After this, they are taken to the main application screen, where they can see their username, money, and a list of their dragons. Players start with no money (or some base amount?) and their one dragon. They are now fully set up and playing the game.

## Laying an egg

Next to each dragon in the player's list of dragon, there is either the time that the dragon can next lay an egg, or a button to lay an egg. If the player chooses to lay an egg, they are taken to a screen displaying all of the details (time, location, egg stats), which has a button to confirm the choice. If the choice is confirmed, it is logged, and all players within the area (including the original user) now receive a notification that they must leave the area.

The notification contains the lay time of the egg that was placed. A player can click on the notification, and this takes them to a screen in the application that contains a timer with the remaining time, as well as a map highlighting the player's location, the location where the egg was laid, and the damage radius. Should the player successfully leave the area in time, this is indicated in real time on the screen. However, should the player be caught in the area when the egg is done being laid, their dragons receive damage based on the distance to the egg, and stats of the egg and the player's dragons. If all of the player's dragons are knocked out, the player loses money (and may suffer additional consequences as well?).

The player that laid the egg, after this process is over, earns money based on how much damage was done to other players' dragons, and their dragon also receives experience. When a dragon earns enough experience, it levels up and earns points that can be put toward improving its various stats. The dragon that laid the egg is now on cooldown, and has a period of time before it can lay another egg.

In a rare occurrence, dragon eggs sometimes result in the birth of a new dragon, rather than dealing damage in an area. If this is the case, the player that laid the egg has the opportunity to claim the dragon if they have the capacity.