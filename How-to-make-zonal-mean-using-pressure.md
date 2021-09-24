```python
sys.path.append(pygtool)
import pygtool

# set data
ch4 = pygtool.read3d("ch4_p",z=30)
ch4 = ch4.getarr()
ch4 = np.where(ch4 < 0, np.nan, ch4)

sigma=pygtool.readpressure(z=30,gtaxfile='GTAXLOC.STDPL30')
pres = sigma.get_pressure()[:,0,0]

geogrid=pygtool.readgrid()
lon,lat=geogrid.getlonlat()

yy,zz=np.meshgrid(lat,pres)

# make graphic 
plt.rcParams["font.size"] = 13
fig,ax,cbar = pygtool.gtplot.zonal_contourf(yy,zz,ch4,cmap="jet",levels=np.arange(1.4,2.04,0.04))
ax.set_ylim(1000, 1.0e-02)
ax.set_yticks(np.arange(100,1000.1,100))
ax.set_xticks(np.arange(-90,90.01,30))
ax.set_facecolor('gray')
ax.set_ylabel("pressure[hPa]")
ax.set_title("CH$_4$")
plt.show()
```

