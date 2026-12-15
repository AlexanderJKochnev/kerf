# kerf
3d-2d modeling

# при первом запуске выполнить 
    docker exec -it kerf python -m kerf_core.db.migrations.runner

# установка пароля

docker exec -it kerf python -c "
import asyncio
from kerf_core import node_credential
from kerf_core.db.connection import create_pool

async def main():
    pool = await create_pool()
    try:
        async with pool.acquire() as conn:
            await node_credential.set_password(conn, '-Lu0YZ2MIG-fCs')
    finally:
        await pool.close()
    print('Password set.')

asyncio.run(main())
"

# criptography добавить эту строку в Dockerfile
RUN pip install cryptography