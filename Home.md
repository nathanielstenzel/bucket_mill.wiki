# Welcome to the bucket_mill wiki!
***
## **What is bucket_mill?**

A bucket milling (as opposed to bucket filling) algorithm for CNC milling rough cuts for cutting only a little bit at a time. It can also do final cuts for which it will try to match the end mill to the crevaces that you are trying to make.

I would like to point out that this code might not be the most effective when compared to a number of commercial tools and it might not be as good as some free tools our there. It is not meant to be. This is merely a fun project for me.

I first came up with the idea for this project when I saw that the tool path that one free tool that I had was cutting deep without any consideration for how deep I could cut at a time. I have a ShapeOko2 CNC mill and the a weak dremel tool for the cutting part. It can't cut very deep at a time without missing steps.

I have zigzag and trace style rough cuts. I have ball/sphere, cylinder and V bit (you set the angle) final cuts.

These algorithms might not take advantage of the idea that the dremel bit cuts more than 1 mm at a time. After it does, it should be a bit faster.

The measurements are assumed to be in milimeters.

If you like this project, you could go to https://www.paypal.me/NathanielStenzel to send me money as a thanks...if you want to.

***
## **What is broken?**
Not as much as there used to be. Now most of it is STL related. See the issues link.

**Rough cuts might not be 100% yet for STL images**

***
## **Notes**
I just posted some issues for the first time on 4/3/2017 to help me keep track of what I need to fix and as a warning to those who may try to use this.
The amount of resistance that the endmill receives must be minimal when doing a final pass. Therefore, skipping rough cuts is bad.

***It would be helpful to have someone to test or otherwise evaluate the cut paths. I can not claim to be an expert and I never used the professional CAM tools before.***