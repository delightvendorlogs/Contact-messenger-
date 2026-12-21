# Android / Termux WhatsApp connection

## Important limitation

This project currently uses a manual WhatsApp hand-off (wa.me). It does not send messages automatically.

Baileys is an unofficial WhatsApp Web client. Its maintainers explicitly discourage bulk/automated messaging, and using it for campaigns can lead to account restrictions. This repository will not implement an unofficial bulk-sending engine or bypass WhatsApp's messaging controls.

## What can be prepared safely

- Keep the existing Contact Messenger website and Supabase data unchanged.
- Continue to require explicit opt-in before a contact is eligible.
- Keep campaign preview, recipient counts, exclusions, and audit/progress records.
- Use WhatsApp's supported business messaging route for automated delivery, or retain the existing user-reviewed WhatsApp hand-off.

## Why Termux is not a dependable free server

Termux can run Node.js locally without a hosting subscription, but Android may suspend or kill background processes, and the server is unavailable whenever the phone is offline or the process stops. It is suitable for learning and local experiments, not a dependable always-on campaign service.

## Do not put secrets in this repository

Never commit WhatsApp session credentials, Supabase service-role keys, access tokens, or private contact exports. The existing Supabase publishable key in the website is intended for browser use under Row Level Security; it is not a server secret.

## Official references

- Baileys project: https://github.com/WhiskeySockets/Baileys
- Termux: https://termux.dev/