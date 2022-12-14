# Creating a Generator

For this example, I will use the solar generator in the ContentExamples folder.

Firstly, add the BP_ElectricConnectionPoint component and set the location to where the cable shouild be connected.

![image](https://user-images.githubusercontent.com/69459631/207594773-e54ac049-2d79-477c-afd3-1f8093324ad1.png)

Select the component and head into the details panel, and then into the Power Settings section, which will look as such:

![image](https://user-images.githubusercontent.com/69459631/207595547-adfcb4fb-ca39-44bd-bcca-938a940b92e2.png)

Connection type will be source since the solar panel will be an energy source. A source will have tick enabled, so decreasing tick delay will improve performance.
The energy storage can be set to any positive float, it represents the total energy (in Joules) that the component can hold. It will not go above this limit, which I set to 128.0.

Then to produce electricity, I used the following bluerint:

![image](https://user-images.githubusercontent.com/69459631/207594598-0fbb387a-3e2a-4426-ba1d-9316abfdbc8e.png)

Where ProductionRate is a variable created, which expresses energy produced every second (measured in Watts).
To increase performance, increase tick delay to higher values.


# Creating a Consumer

As a power consumer, I will use the Spotlight from ContentExamples.

Add the BP_ElectricConnectionPoint component and set the location to the cable connection location.

![image](https://user-images.githubusercontent.com/69459631/207604557-b4f57bf7-028c-4c97-b21f-20ebcd66becd.png)

As shown, I also added a spotlight component and a floating point variable named MaxConsumption (measured in Watts), which I set to 64.0.

In the BP_ElecticConnectionPoint details, shown below, set the connection type to consumer and set the Energy Capacity to the desired value (in Joules).

In the graph editor, I used the following to set the intensity:

![image](https://user-images.githubusercontent.com/69459631/207606231-a16cd455-664a-475a-b7c2-d25528d011b2.png)

And then the following to consume the energy:

![image](https://user-images.githubusercontent.com/69459631/207606465-5b373bc8-2dbf-4409-a629-0a1a61a17515.png)

Where the floating point connection goes to the clamp node and the exec node goes to the set intensity node, both from the previous image.

# Creating a Relay

For a relay, I will use the power pole from the CotentExamples.

![image](https://user-images.githubusercontent.com/69459631/207607772-be25c5b6-50fd-4dfa-9147-0bb6cf89eba9.png)

Simply add the component, set the location, and adjust the settings as shown. Relays **do not** hold electricity, so changing the EnergyStorage value will have no effect.