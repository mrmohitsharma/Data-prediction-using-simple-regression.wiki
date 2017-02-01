# Welcome to the Data-prediction-using-simple-regression wiki!
**NOTE**
#to check avaible data set -data()

# to use data base- data(airquality)
# show heading or variable -names(airquality)

#"Ozone"   "Solar.R" "Wind"    "Temp"    "Month"   "Day"

# show grpph btw - plot(Ozone~Solar.R,data=airquality)

#calculate mean - mean(airquality$Ozone) error remove NA 

# show mean value remove Na - mean(airquality$Ozone,na.rm=T)

#store in a variable to plot a line
mean.Ozone=mean(airquality$Ozone,na.rm=T)

#plot a line on Ozone mean values - abline(h=mean.Ozone)

#use lm to fit the regression line though these data - model1=lm(Ozone~Solar.R,data=airquality)

# plot a line of reg. - abline(model1,col="red")

data()
data(women)
names(women)
plot(height~weight,women)
mean.womenh = mean(women$height)
abline(h=mean.women)
abline(h=mean.womenh)
modela = lm(height ~  weight, data= women)
modela
abline(modela, col= "red")
varonica = data.frame(weight=400)
predict(modela,varonica)
show(women)
Jass = data.frame(weight=122)
predict(modela,Jass)
