## Issue - RandomVector is broken on Linux binaries compiled with symbols
If your codebase utilizes the `RandomVector` function to create random vector values, they will break on Linux servers with binaries that were compiled with symbols. This is because this function uses the `rand` function to generate random values, which is calculated differently on g++, Linux's compiler, compared to MSVC, Windows's compiler for this project. If a Linux user joins a Windows server however this will not be an issue.

I am going to show you how to fix this via an example.

In this example, the flamethrower code used `RandomVector` to have the flames come out slightly offset so they look more natural.
If we replace `RandomVector` with `::RandomFloat`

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
pFlame->m_vecBaseVelocity += Vector( ::RandomFloat( min, max ), ::RandomFloat( min, max ), ::RandomFloat( min, max ) );
pFlame->m_vecAttackerVelocity = pOwner->GetOwnerEntity()->GetAbsVelocity();

pFlame->SetAbsVelocity( pFlame->m_vecBaseVelocity );	
// Setup the initial angles.
pFlame->SetAbsAngles( vecAngles );
```

### Credits
Thanks to Bryson for finding this bug, fixing it and implementing it into Open Fortress