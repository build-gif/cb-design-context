{\rtf1\ansi\ansicpg1252\cocoartf2870
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fnil\fcharset0 Menlo-Regular;}
{\colortbl;\red255\green255\blue255;\red221\green221\blue221;\red19\green19\blue19;\red205\green204\blue213;
\red119\green179\blue197;\red245\green188\blue80;}
{\*\expandedcolortbl;;\cssrgb\c89412\c89412\c89412;\cssrgb\c9412\c9412\c9412;\cssrgb\c83922\c83922\c86667;
\cssrgb\c53333\c75294\c81569;\cssrgb\c97255\c78039\c38431;}
\paperw11900\paperh16840\margl1440\margr1440\vieww11520\viewh8400\viewkind0
\deftab720
\pard\pardeftab720\partightenfactor0

\f0\fs24 \cf2 \cb3 \expnd0\expndtw0\kerning0
\outl0\strokewidth0 \strokec2 #\cf4 \strokec4  \cf5 \strokec5 Crew of Builders - Product Context\cf2 \cb1 \strokec2 \
\
\cb3 ##\cf4 \strokec4  \cf5 \strokec5 Purpose\cf2 \cb1 \strokec2 \
\cb3 This document is the canonical context seed for Claude Design and for humans designing new versions of Crew of Builders.\cb1 \
\
\cb3 Use this before starting any new flow, screen, or UX experiment.\cb1 \
\
\cb3 ##\cf4 \strokec4  \cf5 \strokec5 Product Snapshot\cf2 \cb1 \strokec2 \
\pard\pardeftab720\partightenfactor0
\cf4 \cb3 \strokec4 -\cf2 \strokec2  \cf6 \strokec6 **Product:**\cf2 \strokec2  Crew of Builders platform\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  \cf6 \strokec6 **Core value:**\cf2 \strokec2  Help members find relevant builders, intros, and opportunities faster.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  \cf6 \strokec6 **Primary surfaces:**\cf2 \strokec2  Onboarding, Profile, Directory, Events, Library.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  \cf6 \strokec6 **Current stack:**\cf2 \strokec2  Next.js App Router + TypeScript + Supabase + Tailwind.\cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf2 \cb3 ##\cf4 \strokec4  \cf5 \strokec5 Primary User Segments\cf2 \cb1 \strokec2 \
\pard\pardeftab720\partightenfactor0
\cf4 \cb3 \strokec4 -\cf2 \strokec2  \cf6 \strokec6 **Builder:**\cf2 \strokec2  Actively building a venture and wants intros, visibility, and tactical support.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  \cf6 \strokec6 **Explorer:**\cf2 \strokec2  Not building yet; wants to learn, connect, and discover opportunities.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  \cf6 \strokec6 **Admin/Ops:**\cf2 \strokec2  Needs clear health signals (quality, activation, conversion) and tools to intervene quickly.\cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf2 \cb3 ##\cf4 \strokec4  \cf5 \strokec5 Jobs To Be Done\cf2 \cb1 \strokec2 \
\pard\pardeftab720\partightenfactor0
\cf4 \cb3 \strokec4 -\cf2 \strokec2  "Help me look legit and clear in under 5 minutes."\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  "Help me find who can help with my current bottleneck."\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  "Help me request warm intros with context."\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  "Help me discover relevant events/content without noise."\cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf2 \cb3 ##\cf4 \strokec4  \cf5 \strokec5 Product Principles\cf2 \cb1 \strokec2 \
\pard\pardeftab720\partightenfactor0
\cf4 \cb3 \strokec4 1.\cf2 \strokec2  \cf6 \strokec6 **Clarity over cleverness**\cf2 \strokec2  - users must understand what to do next immediately.\cb1 \
\cf4 \cb3 \strokec4 2.\cf2 \strokec2  \cf6 \strokec6 **Progressive completion**\cf2 \strokec2  - do not block hard; show high-leverage next steps.\cb1 \
\cf4 \cb3 \strokec4 3.\cf2 \strokec2  \cf6 \strokec6 **Trust through profile quality**\cf2 \strokec2  - visible, structured profiles improve matching.\cb1 \
\cf4 \cb3 \strokec4 4.\cf2 \strokec2  \cf6 \strokec6 **Fast loops**\cf2 \strokec2  - every key action should provide immediate feedback.\cb1 \
\cf4 \cb3 \strokec4 5.\cf2 \strokec2  \cf6 \strokec6 **Operational transparency**\cf2 \strokec2  - admin should quickly identify who needs intervention.\cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf2 \cb3 ##\cf4 \strokec4  \cf5 \strokec5 Current UX Pain Points To Keep In Mind\cf2 \cb1 \strokec2 \
\pard\pardeftab720\partightenfactor0
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Some inputs are hard to perceive as editable.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Hidden state creates confusion ("data is still there but not visible").\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Different parts of the product sometimes use different mental models for the same field.\cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf2 \cb3 ##\cf4 \strokec4  \cf5 \strokec5 North-Star Behavior\cf2 \cb1 \strokec2 \
\cb3 A member can:\cb1 \
\pard\pardeftab720\partightenfactor0
\cf4 \cb3 \strokec4 -\cf2 \strokec2  set up a credible profile quickly,\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  discover relevant people/content,\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  and take 1 meaningful action (intro request, RSVP, message intent) per session.\cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf2 \cb3 ##\cf4 \strokec4  \cf5 \strokec5 Design Constraints\cf2 \cb1 \strokec2 \
\pard\pardeftab720\partightenfactor0
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Keep interactions simple and mobile-first.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Prefer explicit labels and helper text over implicit behavior.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Never require users to infer hidden logic.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Always design empty/loading/error/success states.\cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf2 \cb3 ##\cf4 \strokec4  \cf5 \strokec5 Definition of Done (Design)\cf2 \cb1 \strokec2 \
\cb3 A feature is ready when:\cb1 \
\pard\pardeftab720\partightenfactor0
\cf4 \cb3 \strokec4 -\cf2 \strokec2  primary and edge states are defined,\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  copy and interaction rules are explicit,\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  implementation constraints are respected,\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  and success metrics are attached.\cb1 \
}