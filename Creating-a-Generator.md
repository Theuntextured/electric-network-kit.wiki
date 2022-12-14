For this example, I will use the solar generator in the ContentExamples folder.

Firstly, add the BP_ElectricConnectionPoint component and set the location to where the cable shouild be connected.

![image](https://user-images.githubusercontent.com/69459631/207594773-e54ac049-2d79-477c-afd3-1f8093324ad1.png)

Select the component and head into the details panel, and then into the Power Settings section, which will look as such:

![image](https://user-images.githubusercontent.com/69459631/207595547-adfcb4fb-ca39-44bd-bcca-938a940b92e2.png)

Connection type will be source since the solar panel will be an energy source. A source will have tick enabled, so decreasing tick delay will improve performance.
The energy storage can be set to any positive float, it represents the total energy (in Joules) that the component can hold. It will not go above this limit.

![image](https://user-images.githubusercontent.com/69459631/207594598-0fbb387a-3e2a-4426-ba1d-9316abfdbc8e.png)
