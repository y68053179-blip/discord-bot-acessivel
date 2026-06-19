import discord
from discord import app_commands
import random
import asyncio
import os
from datetime import datetime

# ===================== CONFIGURACAO =====================
intents = discord.Intents.default()
intents.message_content = True

class BotAcessivel(discord.Client):
    def __init__(self):
        super().__init__(intents=intents)
        self.tree = app_commands.CommandTree(self)
    
    async def setup_hook(self):
        await self.tree.sync()
        print("Bot esta online! Comandos sincronizados.")

bot = BotAcessivel()

# ===================== COMANDOS =====================

@bot.tree.command(name="ola", description="O bot te da um oi amigavel!")
async def ola(interaction: discord.Interaction):
    mensagem = "Ola, " + interaction.user.mention + "! Que bom te ver por aqui!"
    await interaction.response.send_message(mensagem)

@bot.tree.command(name="piada", description="Conta uma piada divertida")
async def piada(interaction: discord.Interaction):
    piadas = [
        "Por que o livro de matematica estava triste? Porque tinha muitos problemas!",
        "Por que o programador prefere o modo escuro? Porque a luz atrai bugs!",
        "Como o robo propoe para a robo? Voce processa meu coracao?",
        "Por que o Discord e o melhor lugar pra programador? Porque aqui todo mundo da join!"
    ]
    await interaction.response.send_message(random.choice(piadas))

@bot.tree.command(name="info", description="Mostra informacoes do servidor")
async def info(interaction: discord.Interaction):
    guild = interaction.guild
    embed = discord.Embed(title=guild.name, color=0x7289da)
    embed.add_field(name="Membros", value=str(guild.member_count), inline=True)
    embed.add_field(name="Criado em", value=guild.created_at.strftime("%d/%m/%Y"), inline=True)
    embed.add_field(name="Voce entrou em", value=interaction.user.joined_at.strftime("%d/%m/%Y"), inline=True)
    await interaction.response.send_message(embed=embed)

@bot.tree.command(name="lembrete", description="Cria um lembrete simples")
@app_commands.describe(minutos="Tempo em minutos", mensagem="O que devo te lembrar?")
async def lembrete(interaction: discord.Interaction, minutos: int, mensagem: str):
    if minutos < 1 or minutos > 1440:
        await interaction.response.send_message("O tempo deve ser entre 1 minuto e 24 horas (1440 minutos).")
        return
    
    resposta = "Lembrete configurado! Vou te lembrar em " + str(minutos) + " minutos."
    await interaction.response.send_message(resposta)
    
    await asyncio.sleep(minutos * 60)
    try:
        await interaction.user.send("Lembrete! " + mensagem)
    except:
        pass

@bot.tree.command(name="ajuda", description="Mostra todos os comandos")
async def ajuda(interaction: discord.Interaction):
    embed = discord.Embed(
        title="Bot Acessivel - Ajuda",
        description="Comandos faceis e uteis:",
        color=0x00ff00,
        timestamp=datetime.now()
    )
    embed.add_field(name="/ola", value="Te dou um oi carinhoso", inline=False)
    embed.add_field(name="/piada", value="Uma piada pra alegrar seu dia", inline=False)
    embed.add_field(name="/info", value="Informacoes do servidor", inline=False)
    embed.add_field(name="/lembrete <minutos> <mensagem>", value="Crio um lembrete pra voce", inline=False)
    embed.set_footer(text="Desenvolvido para ser simples e util")
    
    await interaction.response.send_message(embed=embed)

# ===================== INICIALIZACAO =====================
if __name__ == "__main__":
    token = os.getenv("DISCORD_TOKEN")
    if not token:
        print("Token nao encontrado! Coloque seu token na variavel de ambiente DISCORD_TOKEN")
    else:
        bot.run(token)
