## Issue - Linux breaks RandomVector
If your codebase (it most likely does) utilizes `RandomVector` to create random values for weapons, they will break on Linux clients and servers. If a Linux user joins a Windows server however this will not be an issue.

However I am going to show you how to fix this via an example.

In this example, the flamethrower code used `RanomVector` to send the flames in random directions.
If we replace `RancomVector` with `::RandomFloat`

**Before:**
```cpp
AngleVectors( vecAngles, &vecForward, &vecRight, &vecUp );

float velocity = tf_flamethrower_velocity.GetFloat();
pFlame->m_vecBaseVelocity = vecForward * velocity;
pFlame->m_vecBaseVelocity += RandomVector( -velocity * tf_flamethrower_vecrand.GetFloat(), velocity * tf_flamethrower_vecrand.GetFloat() );
pFlame->m_vecAttackerVelocity = pOwner->GetOwnerEntity()->GetAbsVelocity();
pFlame->SetAbsVelocity( pFlame->m_vecBaseVelocity );	
// Setup the initial angles.
pFlame->SetAbsAngles( vecAngles );
```

**After:**
```cpp
AngleVectors( vecAngles, &vecForward, &vecRight, &vecUp );

float velocity = tf_flamethrower_velocity.GetFloat();

float min = -velocity * tf_flamethrower_vecrand.GetFloat();
float max = velocity * tf_flamethrower_vecrand.GetFloat();

pFlame->m_vecBaseVelocity = vecForward * velocity;
// RandomVector does not allow the flame entities to be spawned properly on linux, due to it using rand()
pFlame->m_vecBaseVelocity += Vector( ::RandomFloat( min, max ), ::RandomFloat( min, max ), ::RandomFloat( min, max ) );
pFlame->m_vecAttackerVelocity = pOwner->GetOwnerEntity()->GetAbsVelocity();

pFlame->SetAbsVelocity( pFlame->m_vecBaseVelocity );	
// Setup the initial angles.
pFlame->SetAbsAngles( vecAngles );
```

### Credits
Thanks to Bryson for finding this bug and implementing it into Open Fortress