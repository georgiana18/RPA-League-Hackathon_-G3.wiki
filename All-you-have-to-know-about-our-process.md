NAME: Simulator Credite
SUMMARY: Procesul presupune simularea obtinerii unui credit pentru clientii eligibili, precum si selectarea celei mai avantajoase variante de credit si afisarea detaliilor aferente acestora.

How to run:
1. Clone the git repo
2. Import the project into UIPath Studio
3. Run Main
4. A pop-up window will show up. You have to type a CUI ( ex. 6693429) and to choose a Credit Type from drop down label. (alternatively we used UIPath Orchestrator to create a Queue of inputs but we commented that piece of code for a more controlative environment for debugging solution)
CUI LIST: 31875758 ; 6693429; 14539260; 1106817;28708334;7403230;
5. The Client will recieve an Email with information extracted in workflows; To edit the email input go to NotificareClient workflow