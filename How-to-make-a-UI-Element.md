1. Create a Widget Blueprint
![image](https://github.com/ACassiusD/TowerDefense/assets/18119577/3f3f4f97-7830-4725-b649-b7fcbd23511a)
2. In the blueprint, add a Canvas or Horizontal Box as a container
3. Add whatever elements you need inside (buttons, text, images, etc.)![Pasted image 20240709224512](https://github.com/ACassiusD/TowerDefense/assets/18119577/e342b0a5-8995-4732-b2bb-596c936fa5d6)

4. Add a Blueprint that will act as a manager for that UI element i.e. ScoreManager
5. In your manager Blueprint event graph, On BeginPlay node, add the UI widget to the scene.
![Pasted image 20240709223642](https://github.com/ACassiusD/TowerDefense/assets/18119577/acb59d5d-4e34-43e1-9d70-7d54aa92c267)
6. If needed, In your widget blueprint, you can create custom events like updating the text of a textbox, in the graph Tab 
![Pasted image 20240709224349](https://github.com/ACassiusD/TowerDefense/assets/18119577/94627b9d-cd32-4129-a807-7513a3b4e70a)
7. When game starts, you should see your UI 
![image](https://github.com/ACassiusD/TowerDefense/assets/18119577/b19f3530-f887-4792-be25-2f31de9c7f4a)
