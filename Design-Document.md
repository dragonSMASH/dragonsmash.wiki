# Overview

dragonSMASH is an massively multiplayer, real-time game with online-offline interaction. Players compete with users in the same area, and lay dragon eggs that deal damage when hatched to those users' dragons. Players gain points from laying eggs and damaging other players' dragons, and can use points to buy various dragons, items, and effects. The following sections describe in more detail the technical details of the project, and the design details of the game.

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

## Application