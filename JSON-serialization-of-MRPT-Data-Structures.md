# General Format
```javascript
{
 result : ...,
"id" : id
}
```
### * CPoint2D 
```javascript
result = 
{
 "datatype" : this->GetRuntimeClass->className,
 "version" : 1,
 "x" : m_coords[0],
 "y" : m_coords[1]
}
```
### * CPoint3D 
```javascript
result = 
{
 "datatype" : this->GetRuntimeClass->className,
 "version" : 1,
 "x" : m_coords[0],
 "y" : m_coords[1],
 "z" : m_coords[2]
}
```
### * CPoint2DPDFGaussian 
```javascript
result = 
{ 
 "datatype" : this->GetRuntimeClass->className,
 "version" : 1,
 "point" : CPoint2D(mean).serializeTo<Json::Value>(),
 "covariance" : [cov[0],cov[1]]
}
```
### * CPointPDFGaussian 
```javascript
result = 
{ 
 "datatype" : this->GetRuntimeClass->className,
 "version" : 1,
 "point" : CPoint3D(mean).serializeTo<Json::Value>(),
 "covariance" : TBD
}
```
### * CPose2D
```javascript
result = 
{
 "datatype" : this->GetRuntimeClass->className,
 "version" : 1,
 "x" : m_coords[0],
 "y" : m_coords[1],
 "phi" : m_phi
}
```
### * CQuaternion
```javascript
result = 
{
 "datatype" : "CQuaternion",
 "version" : 1,
 "r" : (*this)[0];
 "x" : (*this)[1];
 "y" : (*this)[2];
 "z" : (*this)[3];
}
```
### * CPose3DQuat
```javascript
result = 
{
 "datatype" : this->GetRuntimeClass->className,
 "version" : 1,
 "point" : CPoint3D(m_coords[0],m_coords[1],m_coords[2]).serializeTo<SCHEMA_CAPABLE>(),
 "orientation" : m_quat.serializeTo<SCHEMA_CAPABLE>();
}
```
### * CPointPDFParticles 
```javascript
result = 
{
 "datatype" : this->GetRuntimeClass->className,
 "version" : 1,
 "particles" : [{"log_w" : log_w, "point" : d.serializeTo<Json::Value>()},{...}....]
}
//The number of particles is implicit in the size of array
```