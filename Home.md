# zgm-srv

zgm-srv is a template for creating fast multithreaded game backends with the safety and versatility of Rust, powered by Actix.
It is designed around party based casual games so using it for more action packed complex games may not be such a good idea.
Communication is done over websockets and TCP and messages are serialised using JSON (Binary is WIP). Includes boilerplate code
for session management, state restoration upon reconnection, matchmaking, and room management.