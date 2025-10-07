## Constellation design

A single satellite in MEO with enough transit power to get the required data rate (omni transmitters are usually fine), in the right band for the ground stations, and at a sufficiently high altitude to be above the horizon for the stations to be linked for about 15 minutes per day should be sufficient to satisfy all of the experimental contracts.

However, bear in mind that once sustained connections are required for the later contracts, more satellites are needed. The following are possible:
- A constellation of satellites in inclined MEO,
- A GEO satellite for each link (e.g., one above the Atlantic, one above the Pacific, etc.),
- A Молния constellation.

Other options are possible; for instance, an MEO constellation providing some basic global level of service could be complemented by GEO or Молния satellites providing additional capacity in some regions.

The ground stations for the telecommunications contracts up the mid-seventies are large dishes with a lot of transmission power. It is therefore viable to use relatively modest antennas on the satellites for ground-to-satellite and satellite-to-ground communications.  In contrast, intersatellite communications are for all practical purposes outside the reach of the technology available in that timeframe. If a link cannot be established directly, it is best to bounce the signal between the ground and relay satellites in space.

Always keep geometry in mind when designing your constellations. Satellites can only serve as a relay between two ground stations if they are visible from both, and, all other things being equal, perform better when they are higher above the horizon. A 5000 km orbit with a 50° inclination will provide some coverage on the North Atlantic link, and can form the basis for a useful constellation; an equatorial 5000 km orbit will be useless, as it will always be either under the horizon or very low above it for the ground stations near 50° N.


## Spacecraft design

### How to choose the optimal antenna
First off, let's cover some basic terminology. An omnidirectional antenna transmits in all directions equally (in KSP). It's like a candle - it provides light in all directions, but this light isn't very bright. A directional antenna, on the other hand, transmits primarily in one direction - just like a flashlight. Omnidirectional antennas are easy to use, and they are sufficient for the early contracts, but they are never the best choice, unless you know exactly what are you doing.

Near Future Exploration mod is recommended because of its wide selection of different antennas.

Next term is beamwidth (here specifically the half-power beam width). 
The power transmitted by a directional antenna pointed along some axis falls off as angle to that axis increases.  At some angle, that power is half of what it is on the axis. That angle is half the beamwidth. Within a cone whose aperture (see Figure 1) is the beamwidth, any receiver receives at least half of the power it would receive if the transmitting antenna were pointed directly at that receiver.

| Figure 1. A cone with aperture $$2\theta$$. |
|---|
| <img src=https://upload.wikimedia.org/wikipedia/commons/3/3d/Cone_with_labeled_Radius%2C_Height%2C_Angle_and_Side.svg width=400> |

Now let's bring in some math.

###### _(github's display of the below equations occasionally breaks and makes them look very strange, if this happens then refresh the page)_
![](https://i.imgur.com/7pypAtY.png)

In the foregoing figure, $$\alpha_i$$ is the angle subtended by the Earth from spacecraft $$i$$ located at $$S_i$$; $$R$$ is the radius of the Earth.
The following treatment applies to both satellites $$i=1$$ and $$i=2$$, where we let $$S$$ stand for $$S_i$$ and $$\alpha$$ stand for $$\alpha_i$$. Let $$H$$ be the altitude of the spacecraft, $$H=SG$$.

$$H=\frac{R}{\sin\ \frac{\alpha}{2}}-R=R\left(\frac{1}{\sin\ \frac{\alpha}{2}}-1\right)$$ - This equation is used to calculate the minimum orbit height for a given beamwidth $$\alpha$$, which allows the antenna to be able to see the visible disk of Earth.

$$\alpha=2\ \arcsin\ \frac{R}{R+H}$$ - This equation is used to calculate the minimum antenna beamwidth for a given altitude $$H$$ (for example, when designing a geostationary satellite).

$$\beta=\arccos\ \frac{R}{R+H}$$ - This equation is used to calculate the size of the visible sector of Earth for a given altitude $$H$$, as measured by its half-aperture. The angle $$\beta$$ is always less than 90°, that is, less than half of the Earth is visible, which is the maximum for any sphere at infinity. For an equatorial orbit, $$\beta$$ is the maximum latitude visible from the satellite.

As can be seen from the figure, a satellite at lower altitude, such as $$S_1$$, requires a larger beamwidth (and thus a dish with a smaller gain) to cover the visible portion of the Earth, which is itself smaller. A satellite at a higher altitude, such as $$S_2$$, can use a narrower beam (a dish with a higher gain) to cover the visible portion of the Earth, which can be up to nearly half the Earth. The higher satellite, however, will incur a larger path loss due to the greater distance. 

Real Antennas gives us two cones as a guide to evaluate pointing losses. The primary (dark pink) cone is 1 half-power beamwidth in aperture; it has a 3 dB penalty (2× less reception compared to head-on) for being on the edge of it. The secondary (light pink) cone is 2 beamwidths in aperture, and has a 10 dB penalty (10× less reception compared to head-on) for being on the edge of it. Past this is a 200 dB penalty, which is essentially 0, so it is not used. Below are 2 pictures of the same antenna at their respective altitudes to show the different cones. (highlighted in red to make them stand out more)
![image](https://github.com/user-attachments/assets/f0b32dc1-2402-4e84-b93a-fe209525ab49)
![image](https://github.com/user-attachments/assets/d053fd62-b062-43e3-b20f-1fea3b541e57)


### Power requirements

Now let's talk power. In order to figure out how much transmit power our antenna should have, we need to use the antenna planner.
![image](https://github.com/user-attachments/assets/1a92e893-7dc1-4a48-907f-04b23e1ac6f5)

Click the Antenna planner button (1), choose the desired ground station and set the desired orbit's altitude. First, crank the transmit power slider (2) all the way to the right to get an idea about the upper theoretical bandwidth limit (check the achieved rate (3)). After that, adjust the power slider to the lowest value still allowing to transmit at max rate (or the rate of your preference). Done? Not yet. The problem is, the antenna planner doesn't take into account pointing losses. For example, if we want to transmit to Moscow from an equatorial satellite aimed at the center of the Earth, we're gonna experience significant pointing losses, thus never achieving the planned rate. What should we do? Add more power! All we need to do is to add 3 dBm (+1 for margins) of transmit power to offset the 3 dB penalty, and we're done! We could do the same with the 10 dB cone, but by that point the pointing losses will be very severe. Additionally, if we decrease our antenna's gain by 6 dB, we would worsen the efficiency of the antenna but increase our beamwidth by 2×, and therefore we could go to a lower altitude and still have Earth within the primary cone, meaning that we could save 1 dBm of transmit power in comparison to using the secondary cone of the higher gain antenna yet still get the same reception at the same altitude.

It's worth noting that not all ground stations are equal. If your satellite serves a connection for a station weaker than planned, it's gonna need to use more power than expected. But I'm sure now you'll be able to deal with such kind of issues.